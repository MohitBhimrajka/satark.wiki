# Technologies Used

## Programming Languages

| Language | Version | Usage |
|----------|---------|-------|
| **Python** | 3.11+ | Backend API, AI pipeline, PDF generation, database ORM |
| **TypeScript** | 5.8+ | Frontend application, type-safe API client, React components |
| **SQL** | PostgreSQL 15 | Database queries, migrations, aggregations |
| **HTML/CSS** | HTML5 + CSS3 | Page structure (via JSX/TSX), styling (via Tailwind) |

## Backend Frameworks & Libraries

| Technology | Version | Purpose |
|-----------|---------|---------|
| **FastAPI** | Latest | High-performance async Python web framework |
| **SQLAlchemy** | 2.x | ORM for database models and queries |
| **Alembic** | Latest | Database schema migration management |
| **Pydantic** | 2.x | Request/response validation, settings, AI output schemas |
| **pydantic-settings** | Latest | Environment variable management |
| **PyJWT** | 2.9.0 | JSON Web Token creation and validation |
| **bcrypt** | Latest | Password hashing (60 rounds) |
| **google-genai** | Latest | Google Gemini API client for AI analysis |
| **google-cloud-storage** | Latest | GCS file upload/download operations |
| **ReportLab** | Latest | PDF report generation (9-section branded reports) |
| **Gunicorn** | Latest | Production WSGI server with Uvicorn workers |
| **python-multipart** | Latest | Multipart form data parsing (file uploads) |

## Frontend Frameworks & Libraries

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js** | 15.x | React meta-framework with App Router and server components |
| **React** | 19 | UI component library |
| **Tailwind CSS** | 3.4+ | Utility-first CSS framework with custom design tokens |
| **Framer Motion** | 11.x | Page transitions, micro-animations, spring physics |
| **Recharts** | 3.x | Dashboard charts (donut, area, bar) |
| **Radix UI** | Latest | Accessible, unstyled UI primitives |
| **React Hook Form** | Latest | Performant form state management |
| **Zod** | Latest | TypeScript-first schema validation for forms |
| **Lucide React** | Latest | Icon library (200+ icons) |
| **clsx + tailwind-merge** | Latest | Conditional CSS class composition |

## DevOps & Infrastructure

| Tool | Purpose |
|------|---------|
| **Docker** | Containerization of backend and frontend services |
| **Docker Compose** | Multi-service orchestration (PostgreSQL + backend + frontend) |
| **Google Cloud Run** | Serverless container hosting (auto-scaling, HTTPS) |
| **Cloud SQL** | Managed PostgreSQL 15 database |
| **Google Cloud Storage (GCS)** | Evidence file storage with uniform access control |
| **Secret Manager** | Secure storage for API keys, JWT secrets, database URLs |
| **Artifact Registry** | Docker image repository (asia-southeast1) |
| **Cloud Build** | CI/CD pipeline (build, test, deploy on push to main) |

## Development Tools

| Tool | Purpose |
|------|---------|
| **Git** | Version control (112+ atomic, prefixed commits) |
| **GitHub** | Repository hosting, Wiki documentation, issue tracking |
| **pytest** | Backend test framework (52 tests) |
| **ESLint** | TypeScript/JavaScript linting |
| **Prettier** | Code formatting (TypeScript) |
| **Black** | Code formatting (Python) |
| **isort** | Python import sorting |
| **flake8** | Python linting |
| **Make** | Task runner (18 development + deployment commands) |

## Hardware

| Component | Specification |
|-----------|--------------|
| **Development Machine** | Apple MacBook (ARM64 / aarch64) |
| **Production Hosting** | Google Cloud Run (serverless containers, auto-scaling) |
| **Database Server** | Cloud SQL for PostgreSQL 15 (managed, asia-south1 region) |
| **File Storage** | Google Cloud Storage (Standard class, asia-south1) |

No specialized hardware is required. Satark is a fully cloud-hosted application. Both backend and frontend run as Docker containers on Google Cloud Run's serverless infrastructure, which auto-scales based on traffic.

## Key Design Choices

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Auth system | JWT + bcrypt | Self-contained; no external IdP needed for a standalone project |
| AI model | Gemini 3 Flash | Native multimodal (all 6 types in one API), cost-efficient, structured output |
| Async pattern | Polling (not WebSocket) | Simpler, stateless; 5–15s analysis time makes polling imperceptible |
| PDF generation | ReportLab | Pure Python, no system dependencies, lightweight Docker image |
| Storage fallback | Local filesystem | No GCS emulator needed in dev; simple `/app/uploads` + StaticFiles |
| Case numbers | PostgreSQL SEQUENCE | Thread-safe auto-increment (SAT-YYYY-NNNNN format) |

---

**[← System Architecture](System-Architecture)** | **[Methodology →](Methodology)**
