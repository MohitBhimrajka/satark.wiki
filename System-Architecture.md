# System Architecture

## High-Level Architecture

![System Architecture Diagram](images/architecture-diagram.png)

*Figure 1: Three-tier system architecture of Satark — Presentation (Next.js), Application (FastAPI), and Data (PostgreSQL, GCS, Gemini API) layers deployed on Google Cloud Run.*

## Architecture Explanation

Satark follows a **3-tier architecture** with clear separation between the presentation layer, business logic layer, and data layer:

### Tier 1: Presentation Layer (Frontend)

The frontend is a **Next.js 15** application using React 19 with the App Router pattern. It is organized into two route groups:

- **`(public)`** — Landing page, incident submission, case detail view, login, register. No sidebar. Accessible to all users including anonymous guests.
- **`(protected)`** — Dashboard, workbench, admin panel. Requires JWT authentication. Includes sidebar navigation.

Key frontend technologies:
- **Framer Motion** for page transitions and micro-animations
- **Recharts 3** for 6 dashboard chart types
- **Tailwind CSS** for styling with a custom design token system
- **getUserMedia API** for browser-native camera and microphone capture

### Tier 2: Application Layer (Backend)

The backend is a **FastAPI** application with a clean layered architecture:

1. **Routers** (thin controllers) — validate input, delegate to services, format responses
2. **Services** (business logic) — incident CRUD, dashboard aggregations, PDF generation
3. **AI Services** (isolated package) — Gemini client, orchestrator, 6 modality analyzers
4. **Security** — JWT validation, role-based access via dependency injection

The AI analysis follows an **async pattern**:
1. User submits incident → API returns immediately with case ID
2. `BackgroundTasks` triggers the AI orchestrator
3. Orchestrator selects the correct analyzer based on input type
4. Analyzer calls Gemini 3 Flash with structured output schema
5. Orchestrator saves results to the database
6. Frontend polls `/api/incidents/:id` every 2 seconds until analysis completes

### Tier 3: Data Layer

- **PostgreSQL 15** (Cloud SQL) — stores all entities: users, incidents, evidence files, audit logs
- **Google Cloud Storage** — stores uploaded evidence files with SHA-256 checksums
- **Google Gemini API** — external AI service for threat analysis

## Database Schema

![Entity-Relationship Diagram](images/er-diagram.png)

*Figure 2: Entity-Relationship diagram showing the 4 core entities — User, Incident, EvidenceFile, and AuditLog — with their attributes and relationships.*

### Entity Descriptions

| Entity | Records | Purpose |
|--------|---------|---------|
| **User** | Admin, analyst, and guest accounts | Authentication, role-based access, incident assignment |
| **Incident** | Individual cyber threat submissions | Core entity — stores input, AI analysis results, status, priority |
| **EvidenceFile** | Uploaded files (images, audio, video, docs) | Links to GCS storage with SHA-256 integrity checksums |
| **AuditLog** | Action history on every incident | Compliance — who did what, when, from which IP |

### Key Relationships

- **User → Incident** (1:N) — A user can submit many incidents; guests get a UUID token instead of a user link
- **Incident → EvidenceFile** (1:N) — Each incident can have multiple evidence file attachments
- **Incident → AuditLog** (1:N) — Every action on an incident is logged (submission, analysis, status change, report generation)
- **User → AuditLog** (1:N) — Actions are attributed to the acting user (or "AI_AGENT" for automated analysis)

## Modules & Components

| Module | Files | Responsibility |
|--------|-------|----------------|
| **Auth** | `services/auth.py`, `security.py`, `routers/auth.py` | JWT creation/validation, bcrypt hashing, role-based dependencies |
| **Incidents** | `models/incident.py`, `services/incident.py`, `routers/incidents.py` | CRUD operations, case number generation (SAT-YYYY-NNNNN), file uploads |
| **AI Pipeline** | `services/ai/` (client, orchestrator, prompts, analyzers/) | 6-modality analysis, structured output, background task execution |
| **Dashboard** | `services/dashboard.py`, `routers/dashboard.py` | Aggregated stats, 6 chart data queries |
| **Storage** | `services/storage.py` | Dual-backend: local filesystem (dev) / GCS (production) |
| **Audit** | `services/audit.py`, `models/audit_log.py` | Immutable action logging for compliance |
| **Reports** | `services/report.py` | 9-section branded PDF generation with ReportLab |
| **Admin** | `routers/admin.py` | User management, role assignment |

---

**[← Literature Survey](Literature-Survey)** | **[Technologies Used →](Technologies-Used)**
