# Objectives & Scope

## Project Objectives

1. **Design and develop an AI-powered multi-modal threat analysis pipeline** that processes 6 input types — text messages, URLs, images, audio recordings, videos, and documents — using Google's Gemini 3 Flash model with structured JSON output

2. **Implement automated threat classification** categorizing incidents into phishing, malware, fraud, espionage, opsec_risk, or safe — with a quantitative severity score (0–100) and model confidence metrics

3. **Build a real-time Indicator of Compromise (IOC) extraction system** that automatically identifies and catalogs malicious IPs, domains, file hashes, and suspicious URLs from submitted content

4. **Create an intuitive, zero-friction incident submission portal** allowing defence personnel and civilians to report suspicious content without requiring authentication (guest mode with shareable case tracking)

5. **Develop a comprehensive analyst workbench** for CERT-Army operators to triage, prioritize, annotate, and escalate incidents with full case management capabilities

6. **Implement a real-time analytics dashboard** with 6 chart types — classification distribution, severity trends, geographic origin, top IOCs, incident timelines, and AI confidence distribution

7. **Generate professional PDF threat reports** with 9 branded sections including AI analysis results, IOC tables, mitigation playbooks, evidence logs, and audit trails

8. **Integrate browser-native camera and microphone capture** allowing evidence collection directly from the web portal (getUserMedia API)

9. **Deploy the complete system to production** on Google Cloud Run with Cloud SQL, GCS, and Secret Manager — achieving sub-15-second analysis response times

## Scope of the Project

### In Scope

| Area | Details |
|------|---------|
| **Input Modalities** | Text, URL, Image, Audio, Video, Document analysis |
| **AI Model** | Gemini 3 Flash with structured output (Pydantic schemas) |
| **User Roles** | Guest (anonymous), Analyst (triage), Admin (management) |
| **Authentication** | JWT + bcrypt (self-contained, no third-party IdP) |
| **Frontend** | Next.js 15 (App Router) + React 19 + TypeScript |
| **Backend** | FastAPI + Python 3.11 + SQLAlchemy 2.x |
| **Database** | PostgreSQL 15 (Cloud SQL in production) |
| **Storage** | GCS for evidence files, local filesystem for development |
| **Reports** | PDF generation with ReportLab |
| **Deployment** | Google Cloud Run (backend + frontend as separate services) |
| **Audit Trail** | Complete action logging for compliance |

### Out of Scope (Future Work)

- Mobile application (native Android/iOS)
- Multi-language support (Hindi, regional languages)
- Real-time WebSocket notifications
- Integration with external SIEM/SOAR platforms
- Automated incident correlation across multiple reports
- Dark web monitoring and intelligence feeds

## Applications / Use Cases

1. **CERT-Army Incident Reporting:** Defence personnel report suspicious SMS, emails, URLs, or files encountered in the field
2. **Phishing Campaign Detection:** Bulk analysis of reported phishing URLs/messages to identify coordinated campaigns
3. **Social Engineering Alerting:** Audio recordings of suspicious phone calls analyzed for vishing patterns
4. **Document Forensics:** Analysis of potentially compromised PDF/Word/Excel files for embedded malware signatures
5. **Visual Evidence Analysis:** Screenshots and photos of suspicious applications, websites, or physical documents analyzed via AI
6. **Threat Intelligence Dashboard:** CERT-Army leadership monitors threat trends, classification distributions, and geographic patterns

## Expected Outcomes

1. **Reduction in incident triage time** from hours/days (manual) to under 15 seconds (AI-automated)
2. **Standardized threat classification** across all incident types using consistent AI-driven taxonomy
3. **Automated IOC extraction** creating a growing threat intelligence database
4. **Improved analyst productivity** — workbench enables prioritized, filtered case management
5. **Audit compliance** — complete, immutable action logs on every incident
6. **Deployment readiness** — production-grade system on Google Cloud Run, accessible via HTTPS

---

**[← Introduction](Introduction)** | **[Literature Survey →](Literature-Survey)**
