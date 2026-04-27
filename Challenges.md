# Challenges & Limitations

## Problems Faced During Development

### 1. Docker aarch64 Compatibility (SIGILL Crash)

**Problem:** The `cryptography` library version ≥44 causes an illegal instruction (`SIGILL`) crash on ARM64 (aarch64) Docker containers. This manifests as the backend container crashing immediately on startup with no meaningful error message.

**Root Cause:** `cryptography>=44` includes Rust-compiled OpenSSL bindings that are incompatible with certain ARM64 Docker base images.

**Solution:** Pinned `cryptography<44` and `PyJWT==2.9.0` in requirements. PyJWT 2.10+ pulls in the incompatible cryptography versions.

---

### 2. BackgroundTasks and Database Sessions

**Problem:** FastAPI's `BackgroundTasks` execute after the HTTP response is sent. The database session from `Depends(get_db)` is already closed by the time the background task runs, causing "Session is closed" errors.

**Solution:** The AI orchestrator creates its own `SessionLocal()` instance in a `try/finally` block, independent of the request-scoped session.

---

### 3. Frontend-Backend Data Envelope Mismatch

**Problem:** The backend wraps all responses in `{ "data": ... }` per the API standard, but several frontend components were accessing response properties directly (e.g., `res.analysis` instead of `res.data.analysis`).

**Solution:** Systematic audit of all frontend API calls. Refactored `api-client.ts` to consistently unwrap the data envelope, and updated 5+ components (TryItNow, SubmitForm, DashboardView, chart components).

---

### 4. Video Analysis via Files API

**Problem:** Unlike text, images, and audio, video files cannot be sent inline to the Gemini API. They require server-side upload via the Files API, followed by polling the file status from `PROCESSING` to `ACTIVE` before the analysis call can proceed.

**Solution:** Implemented a dedicated upload-and-poll flow in the video analyzer with configurable timeout and exponential backoff.

---

### 5. Cloud SQL Connection from Cloud Run

**Problem:** Cloud Run containers cannot connect to Cloud SQL via standard TCP. They require the Cloud SQL Auth Proxy, which creates a Unix socket connection.

**Solution:** Added `--add-cloudsql-instances` flag to all Cloud Run deploy commands. The `DATABASE_URL` uses the socket path: `postgresql://user:pass@/db?host=/cloudsql/PROJECT:REGION:INSTANCE`.

---

### 6. Camera/Microphone HTTPS Requirement

**Problem:** The HTML5 `getUserMedia()` API (camera and microphone access) requires a secure context (HTTPS). Local development runs on HTTP, making camera/mic features untestable locally.

**Solution:** Camera/mic features are designed to gracefully degrade — they show an informational message on HTTP and only activate on the deployed HTTPS URL. Development testing uses file upload as a workaround.

---

## Limitations of the System

1. **Single AI Model Dependency:** The system relies entirely on Gemini 3 Flash. If the API is unavailable or rate-limited, all analysis stops. A fallback model (e.g., Gemini 2.5 Flash) is planned but not yet implemented.

2. **No Real-Time Notifications:** The current polling pattern (every 2 seconds) introduces a slight delay in result delivery. WebSocket-based push notifications would provide true real-time updates.

3. **English-Only Analysis:** The AI prompts and UI are in English. Multi-language support (especially Hindi for defence personnel) is not yet implemented.

4. **No Incident Correlation:** Each incident is analyzed independently. The system does not yet correlate related incidents (e.g., multiple reports about the same phishing campaign).

5. **Limited Offline Capability:** The system requires an internet connection for both the web portal and AI analysis. No offline submission/queuing is supported.

6. **Camera/Mic on HTTPS Only:** As noted above, camera and microphone capture only work on deployed HTTPS URLs, not on local development.

7. **No Automated Retraining:** The AI model is not fine-tuned on domain-specific data. Future versions could implement feedback loops where analyst corrections improve classification accuracy.

---

**[← Results](Results)** | **[Future Scope →](Future-Scope)**
