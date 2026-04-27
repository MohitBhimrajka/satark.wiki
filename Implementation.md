# Implementation

## Project Setup

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop) (required)
- [Git](https://git-scm.com/downloads)
- A [Gemini API key](https://aistudio.google.com/apikey) for AI analysis

### Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/MohitBhimrajka/satark.git
cd satark

# 2. Configure environment
cp .env.example .env
# Edit .env — add your GEMINI_API_KEY

# 3. Start all services (PostgreSQL + Backend + Frontend)
make up

# 4. Access the application
# Frontend:  http://localhost:3000
# Backend:   http://localhost:8000
# API Docs:  http://localhost:8000/docs

# 5. Seed demo data (optional)
make seed        # Baseline users (admin + analyst)
make seed-demo   # 20 demo incidents for presentation
```

### Available Make Commands

```bash
make up              # Start all services
make down            # Stop all services
make logs-be         # Tail backend logs
make logs-fe         # Tail frontend logs
make test-be         # Run 52 backend tests
make format          # Format Python + TypeScript
make lint            # Lint Python + TypeScript
make migrate-create MSG='description'  # Create Alembic migration
make migrate-up      # Apply migrations
make deploy          # Deploy to Google Cloud Run
```

---

## Code Structure

```
satark/
├── app/                          # FastAPI Backend
│   ├── core/
│   │   ├── settings.py           # Pydantic Settings (all env vars)
│   │   ├── database.py           # SQLAlchemy engine + get_db()
│   │   ├── constants.py          # PRIORITY_MAP, score_to_priority()
│   │   └── logging_config.py     # Structured logging
│   ├── models/
│   │   ├── user.py               # User (guest/analyst/admin)
│   │   ├── incident.py           # Incident (SAT-YYYY-NNNNN)
│   │   ├── evidence_file.py      # EvidenceFile (SHA-256)
│   │   └── audit_log.py          # AuditLog (full history)
│   ├── schemas/                  # Pydantic request/response schemas
│   ├── routers/
│   │   ├── auth.py               # /api/auth/* (login, register, me)
│   │   ├── incidents.py          # /api/incidents/* (CRUD + report)
│   │   ├── analyze.py            # /api/analyze/* (quick scan)
│   │   ├── dashboard.py          # /api/dashboard/* (stats + charts)
│   │   └── admin.py              # /api/admin/* (user management)
│   ├── services/
│   │   ├── ai/                   # AI Analysis Pipeline
│   │   │   ├── client.py         # Gemini client singleton + retry
│   │   │   ├── schemas.py        # ThreatAnalysis output schema
│   │   │   ├── prompts.py        # 6 prompt templates
│   │   │   ├── orchestrator.py   # Routes to analyzer + updates DB
│   │   │   └── analyzers/        # text, url, image, audio, video, doc
│   │   ├── auth.py               # JWT + bcrypt
│   │   ├── incident.py           # Incident CRUD + file uploads
│   │   ├── dashboard.py          # Stats + 6 chart aggregations
│   │   ├── storage.py            # GCS / local dual backend
│   │   ├── audit.py              # Audit trail logging
│   │   └── report.py             # PDF generation (ReportLab)
│   ├── security.py               # get_current_user, require_role()
│   └── main.py                   # App init, CORS, routers
│
├── frontend/src/
│   ├── app/
│   │   ├── (public)/             # Landing, submit, case, login, register
│   │   └── (protected)/          # Dashboard, workbench, admin
│   ├── components/               # 10 component directories
│   ├── hooks/                    # useAuth, usePolling, useIncidents
│   ├── contexts/                 # AuthContext (JWT state)
│   ├── lib/                      # api-client, utils, constants
│   ├── types/                    # TypeScript interfaces (7 files)
│   └── data/                     # demo-samples.json
│
├── tests/                        # 52 backend tests (pytest)
├── scripts/                      # seed_db, seed_demo_data, reset_db
├── deployment/                   # Cloud Run deploy scripts
├── alembic/                      # Database migrations
├── docker-compose.yml            # PostgreSQL + backend + frontend
├── Dockerfile                    # Backend container
├── frontend/Dockerfile           # Frontend container (3-stage)
└── Makefile                      # 18 dev + deploy commands
```

---

## Key Code Snippets

### 1. AI Orchestrator — Background Task Pattern

The orchestrator runs as a FastAPI BackgroundTask after incident submission:

```python
# app/services/ai/orchestrator.py (simplified)

async def analyze_incident(incident_id: str):
    """Background task — runs after API response is sent."""
    db = SessionLocal()  # Own session (request session is closed)
    try:
        incident = db.query(Incident).filter_by(id=incident_id).first()
        incident.status = IncidentStatus.ANALYZING
        db.commit()

        # Select analyzer based on input type
        analyzer = get_analyzer(incident.input_type)
        result: ThreatAnalysis = await analyzer.analyze(
            content=incident.input_content,
            evidence_files=incident.evidence_files,
        )

        # Save AI results
        incident.ai_analysis = result.model_dump()
        incident.classification = result.classification
        incident.threat_score = result.threat_score
        incident.priority = score_to_priority(result.threat_score)
        incident.status = IncidentStatus.ANALYZED
        db.commit()

        # Audit log
        audit_service.log(db, incident_id=incident.id,
                         action="analyzed", details=result.model_dump())
    except Exception:
        incident.status = IncidentStatus.ANALYSIS_FAILED
        db.commit()
    finally:
        db.close()
```

### 2. Structured Output with Pydantic

Every AI response is validated against a strict schema:

```python
# app/services/ai/schemas.py

class ThreatAnalysis(BaseModel):
    classification: Literal["phishing", "malware", "fraud",
                            "espionage", "opsec_risk", "safe"]
    threat_score: int = Field(ge=0, le=100)
    confidence: float = Field(ge=0, le=1)
    summary: str
    indicators: list[str]
    mitigation_steps: list[str]
    risk_factors: list[str]
```

### 3. Role-Based Access Control

FastAPI dependency injection enforces role checks:

```python
# app/security.py

def require_role(*roles: str):
    """Dependency that checks if user has required role."""
    async def _check(user: User = Depends(get_current_user)):
        if user.role not in roles:
            raise HTTPException(403, "Insufficient permissions")
        return user
    return _check

# Usage in router:
@router.get("/api/dashboard/stats",
            dependencies=[Depends(require_role("analyst", "admin"))])
async def get_stats(db = Depends(get_db)):
    return {"data": dashboard_service.get_stats(db)}
```

### 4. Frontend Polling Hook

Custom React hook that polls until analysis completes:

```typescript
// frontend/src/hooks/usePolling.ts

export function usePolling(incidentId: string) {
  const [data, setData] = useState<Incident | null>(null);

  useEffect(() => {
    const interval = setInterval(async () => {
      const res = await apiClient.get(`/incidents/${incidentId}`);
      setData(res.data);
      if (res.data.status !== "analyzing") {
        clearInterval(interval);
      }
    }, 2000);  // Poll every 2 seconds

    return () => clearInterval(interval);
  }, [incidentId]);

  return data;
}
```

---

## Integration Details

### Frontend ↔ Backend

- Frontend calls backend via `NEXT_PUBLIC_API_URL` environment variable
- All API calls go through a centralized `api-client.ts` that handles:
  - JWT token attachment (`Authorization: Bearer <token>`)
  - Response envelope unwrapping (`{ data: ... }`)
  - Error parsing (FastAPI's `{ detail: "..." }` format)

### Backend ↔ AI Service

- All AI calls are isolated in `app/services/ai/`
- The Gemini client is a singleton with retry logic and concurrency control (`asyncio.Semaphore(5)`)
- No router or service calls the AI API directly — only through the orchestrator

### Backend ↔ Storage

- Storage service provides a unified API: `upload_file()`, `get_file_url()`
- In development: files go to `/app/uploads/` served via FastAPI StaticFiles
- In production: files go to GCS bucket `satark-evidence`
- Environment variable `STORAGE_BACKEND` controls the backend (`local` or `gcs`)

---

**Repository:** [github.com/MohitBhimrajka/satark](https://github.com/MohitBhimrajka/satark)

**[← Methodology](Methodology)** | **[Results →](Results)**
