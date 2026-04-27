# Demo

## Live Application

| Service | URL |
|---------|-----|
| **Frontend** | [satark-frontend-1094555524365.asia-southeast1.run.app](https://satark-frontend-1094555524365.asia-southeast1.run.app) |
| **Backend API** | [satark-backend-1094555524365.asia-southeast1.run.app](https://satark-backend-1094555524365.asia-southeast1.run.app) |
| **API Documentation** | [/docs](https://satark-backend-1094555524365.asia-southeast1.run.app/docs) |

## Test Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@satark.gov.in` | `Admin@123` |
| Analyst | `analyst@satark.gov.in` | `Analyst@123` |

## Application Screenshots

### Landing Page
![Landing Page](images/screenshot-landing.png)

### Login Page
![Login Page](images/screenshot-login.png)

### Dashboard (Admin View)
![Dashboard](images/screenshot-dashboard.png)

### Workbench (Analyst View)
![Workbench](images/screenshot-workbench.png)

### Submit Incident Form
![Submit Incident Form](images/screenshot-submit-form.png)

### AI Analysis Results
![AI Analysis Results](images/screenshot-analysis-results.png)

## Demo Flow

### 1. Guest Submission (No Login Required)

1. Open the Satark landing page
2. Scroll to the **"Try It Now"** section
3. Select a tab: URL, Text, Image, Audio, or File
4. Click a **pre-loaded demo sample** or enter your own content
5. Hit **"Analyze"**
6. Watch the animated AI analysis indicator
7. View the full threat report: classification, score, IOCs, playbook

### 2. Full Incident Submission

1. Click **"Report Incident"** in the navbar
2. Choose input type (text, URL, image, audio, video, document)
3. Enter content or upload a file
4. Add an optional description
5. Click **"Submit"**
6. Receive a unique case number (e.g., `SAT-2026-00042`)
7. Get a shareable case URL that tracks your submission

### 3. Analyst Workflow

1. Login as **analyst@satark.gov.in**
2. Navigate to **Workbench** from the sidebar
3. Browse the incident queue — filter by status, type, or search by keyword
4. Click into a case to see the full AI analysis
5. Update the status (investigating → escalated → resolved)
6. Add analyst notes
7. Download the **PDF report**

### 4. Admin Dashboard

1. Login as **admin@satark.gov.in**
2. Navigate to **Dashboard** from the sidebar
3. View 4 stat cards: total incidents, active cases, threats detected, avg threat score
4. Explore 6 interactive charts:
   - Classification distribution (donut)
   - Severity distribution (bar)
   - Incident trend (area)
   - Top IOCs (bar)
   - Status breakdown (bar)
   - AI confidence distribution (bar)
5. Navigate to **Admin** to manage users and roles

### 5. Camera & Microphone (HTTPS Only)

On the deployed HTTPS URL:
1. Go to **"Try It Now" → Image tab**
2. Click **"Use Camera"** to capture a photo of suspicious content
3. Go to **Audio tab** → Click **"Record Audio"** for voice evidence
4. Submit for AI analysis

## Source Code

**Repository:** [github.com/MohitBhimrajka/satark](https://github.com/MohitBhimrajka/satark)

```bash
# Run locally
git clone https://github.com/MohitBhimrajka/satark.git
cd satark
cp .env.example .env    # Add your GEMINI_API_KEY
make up                 # Start all services
# Frontend: http://localhost:3000
# Backend:  http://localhost:8000
```

---

**[← References](References)** | **[Home](Home)**
