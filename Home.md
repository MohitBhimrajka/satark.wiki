# Satark (सतर्क) — AI-Powered Cyber Incident Intelligence Portal

> **Smart India Hackathon 2025** | Problem Statement ID: **25210**  
> **Organization:** Ministry of Defence / CERT-Army  
> **Theme:** Blockchain & Cybersecurity

---

## Team

| Name | Roll No | GitHub |
|------|---------|--------|
| Mohit Bhimrajka | 2304572 | [@MohitBhimrajka](https://github.com/MohitBhimrajka) |

**Guide / Faculty:** Yogesh Haridas Jadhav

---

## Project Domain

**AI + Cybersecurity + Web Development**

Satark sits at the intersection of artificial intelligence, cybersecurity operations, and modern web development — using Large Language Models (LLMs) to automate cyber threat analysis for India's defence sector.

---

## Short Description

Satark is an AI-powered web portal that enables defence personnel and civilians to submit suspicious digital content — URLs, text messages, images, audio recordings, videos, and documents — for automated threat analysis. The system uses Google's Gemini 3 Flash model to classify threats, score severity, extract Indicators of Compromise (IOCs), and generate step-by-step mitigation playbooks. Analysts access a workbench to triage incidents, while admins monitor threat trends via a real-time analytics dashboard.

---

## Problem Statement

**PS ID:** 25210  
**Title:** AI-enabled Cyber Incident & Safety Web Portal for Defence

India's defence sector (CERT-Army) lacks an AI-enabled, structured platform to receive, analyze, and respond to cyber incidents and suspicious digital content submitted by defence personnel. Currently:

- Incidents arrive in multiple formats with no standardized intake
- Manual triage is slow, error-prone, and doesn't scale
- No automated classification or severity scoring exists
- Response playbooks are created manually for each incident
- No centralized dashboard for threat intelligence

### What the PS Demands

1. Accept multi-format forensic samples (text, URLs, images, audio, video, documents)
2. Analyze inputs using AI/ML to identify malicious content, espionage patterns, and targeted threat campaigns
3. Provide real-time alerts and recommended mitigation steps
4. Generate segregated, priority- and risk-wise lists of incidents for CERT-Army
5. Maintain role-based access controls, strict audit trails, and compliance with defence data-security norms

---

## Objectives

1. **Build a multi-modal AI analysis pipeline** supporting 6 input types (text, URL, image, audio, video, document)
2. **Automate threat classification** into 6 categories: phishing, malware, fraud, espionage, opsec_risk, safe
3. **Score threat severity** on a 0–100 scale with confidence metrics
4. **Extract IOCs automatically** — malicious IPs, domains, file hashes, URLs
5. **Generate mitigation playbooks** — ordered, actionable response steps
6. **Provide role-based access** — guest (anonymous submission), analyst (triage), admin (platform management)
7. **Deploy as a production-ready web portal** on Google Cloud Run

---

## Key Features

| Feature | Description |
|---------|-------------|
| **6-Modality AI Analysis** | Text, URL, image, audio, video, and document analysis using Gemini 3 Flash |
| **URL Intelligence** | Google Search grounding + URL Context for real-time domain reputation |
| **Threat Scoring** | AI-generated 0–100 severity score with confidence metrics |
| **Analytics Dashboard** | 6 interactive charts — classification distribution, severity trends, IOC rankings |
| **Case Management Workbench** | Filterable incident queue with analyst controls (status, notes, assignment) |
| **PDF Report Generation** | 9-section branded threat reports downloadable per incident |
| **Camera/Mic Capture** | In-browser photo capture and audio recording for evidence submission |
| **Role-Based Access** | Guest (anonymous), Analyst, Admin roles with JWT authentication |
| **Audit Trail** | Complete action history on every incident |
| **"Try It Now" Demo** | Landing page with pre-loaded threat samples for instant AI analysis |

---

## System Architecture

![System Architecture](images/architecture-diagram.png)

*Three-tier architecture — Next.js 15 (Presentation), FastAPI (Application), PostgreSQL + GCS + Gemini API (Data) — deployed on Google Cloud Run.*

> For detailed architecture documentation, see [System Architecture](System-Architecture).

---

## Live Demo

| Service | URL |
|---------|-----|
| Frontend | [satark-frontend-1094555524365.asia-southeast1.run.app](https://satark-frontend-1094555524365.asia-southeast1.run.app) |
| Backend API | [satark-backend-1094555524365.asia-southeast1.run.app](https://satark-backend-1094555524365.asia-southeast1.run.app) |
| API Docs | [/docs](https://satark-backend-1094555524365.asia-southeast1.run.app/docs) |

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@satark.gov.in` | `Admin@123` |
| Analyst | `analyst@satark.gov.in` | `Analyst@123` |

---

**Repository:** [github.com/MohitBhimrajka/satark](https://github.com/MohitBhimrajka/satark)

**Next Page:** [Introduction →](Introduction)
