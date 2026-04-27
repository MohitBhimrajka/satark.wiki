# Methodology

## Step-by-Step Working of the System

### Step 1: Incident Submission

A user (guest or authenticated) submits suspicious content through the web portal:

1. User visits the Satark landing page
2. Selects input type: text, URL, image, audio, video, or document
3. Enters content (paste text/URL) or uploads a file (drag-and-drop or camera/mic capture)
4. Optionally provides a description and contact information
5. Clicks "Submit" → `POST /api/incidents`

The backend:
- Creates an `Incident` record with status `submitted`
- Generates a unique case number (e.g., `SAT-2026-00042`) using a PostgreSQL SEQUENCE
- Stores any uploaded files to GCS (production) or local filesystem (development)
- Creates an `EvidenceFile` record with SHA-256 checksum
- Generates a `guest_token` (UUID4) for anonymous case tracking
- Returns the case ID and shareable URL immediately
- Triggers AI analysis as a `BackgroundTask`

### Step 2: AI Analysis Pipeline

The analysis runs asynchronously after the API response is sent:

```
Incident Submitted
       │
       ▼
┌──────────────┐
│ Orchestrator │ ← Determines input_type, selects analyzer
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────┐
│           Select Analyzer                 │
│                                           │
│  text → TextAnalyzer                      │
│  url  → URLAnalyzer (+ Google Search      │
│          grounding + URL Context)          │
│  image → ImageAnalyzer (inline bytes)     │
│  audio → AudioAnalyzer (Files API upload) │
│  video → VideoAnalyzer (Files API + poll) │
│  document → DocumentAnalyzer (Files API)  │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│         Gemini 3 Flash API Call           │
│                                           │
│  Input: Prompt template + content         │
│  Config: response_mime_type = JSON        │
│          response_schema = ThreatAnalysis │
│  Concurrency: Semaphore(5)                │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│      Parse & Validate Response            │
│                                           │
│  ThreatAnalysis.model_validate_json()     │
│  → classification, threat_score,          │
│    confidence, summary, indicators,       │
│    mitigation_steps, risk_factors         │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│         Update Database                   │
│                                           │
│  incident.status = "analyzed"             │
│  incident.ai_analysis = result.dict()     │
│  incident.classification = result.class   │
│  incident.threat_score = result.score     │
│  incident.priority = score_to_priority()  │
│  audit_log.create("analyzed")             │
└──────────────────────────────────────────┘
```

### Step 3: Frontend Polling

While the AI processes, the frontend polls for results:

1. After submission, the user sees an "Analyzing..." screen with an animated AI indicator
2. `usePolling` hook calls `GET /api/incidents/:id` every 2 seconds
3. When `status` changes from `analyzing` to `analyzed`, polling stops
4. The full threat report renders with:
   - Classification badge (color-coded)
   - Threat score gauge (0–100, animated)
   - Confidence meter
   - IOC list
   - Mitigation playbook
   - Risk factors

### Step 4: Analyst Triage (Workbench)

Authenticated analysts access the workbench to manage incidents:

1. View all incidents in a filterable, sortable, searchable table
2. Click into a case to see the full AI analysis
3. Update status: investigating → escalated → resolved → closed
4. Add analyst notes and observations
5. Download a branded PDF report
6. All actions are logged in the audit trail

### Step 5: Admin Monitoring (Dashboard)

Admins and analysts access the analytics dashboard:

1. **4 stat cards:** Total incidents, active cases, threats detected, average threat score
2. **Chart A:** Classification distribution (donut chart)
3. **Chart B:** Severity distribution (bar chart)
4. **Chart C:** Incident trend over time (area chart)
5. **Chart D:** Top IOCs (bar chart)
6. **Chart E:** Status distribution (bar chart)
7. **Chart F:** AI confidence distribution (bar chart)

## Algorithms & AI Techniques

### Structured Output Generation

Satark uses Gemini 3 Flash's structured output capability to enforce a strict JSON schema on every AI response:

```python
class ThreatAnalysis(BaseModel):
    classification: Literal["phishing", "malware", "fraud",
                            "espionage", "opsec_risk", "safe"]
    threat_score: int      # 0-100 (AI determines)
    confidence: float      # 0.0-1.0
    summary: str           # 2-4 sentences
    indicators: list[str]  # IOCs: URLs, IPs, domains, hashes
    mitigation_steps: list[str]  # Ordered playbook
    risk_factors: list[str]      # Specific red flags
```

This ensures every response is machine-parseable, validated, and consistent — unlike free-text AI outputs.

### Google Search Grounding (URL Analyzer)

For URL analysis, Satark enables Google Search as a built-in tool:

1. The AI receives the submitted URL
2. Google Search grounding queries real-time threat intelligence databases
3. URL Context tool visits the actual webpage and inspects its content
4. The AI combines real-time intelligence with page analysis for its classification
5. Falls back to ungrounded analysis if grounding tools fail

### Concurrency Control

An `asyncio.Semaphore(5)` limits parallel AI calls to prevent API quota exhaustion. This is configurable via the `AI_CONCURRENCY_LIMIT` environment variable.

## Data Flow

```
User Input → API Gateway → Validation → DB Insert → Background Task
                                                          │
                                                    AI Orchestrator
                                                          │
                                                    Gemini 3 Flash
                                                          │
                                                    Structured Output
                                                          │
                                                    DB Update + Audit Log
                                                          │
                                              Frontend Polling ← Result Display
```

---

**[← Technologies Used](Technologies-Used)** | **[Implementation →](Implementation)**
