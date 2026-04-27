# Introduction

## Background

Cybersecurity incidents targeting India's defence infrastructure have increased significantly in recent years. Defence personnel encounter suspicious digital content daily — phishing SMS messages, malicious URLs, suspicious emails with attachments, recorded phone calls from social engineers, and potentially compromised documents. The Computer Emergency Response Team for the Army (CERT-Army) requires a structured, AI-enabled platform to efficiently receive, classify, and respond to these incidents.

Currently, incident reporting relies on fragmented channels — emails, phone calls, and manual forms — with no standardized intake, automated analysis, or centralized tracking. This results in delayed response times, inconsistent classification, and lost intelligence.

## Motivation

The motivation for building Satark stems from three critical gaps:

1. **Speed Gap:** Manual triage of cyber incidents takes hours or days. An AI-powered system can classify threats in under 15 seconds, enabling near real-time response.

2. **Scale Gap:** Human analysts cannot keep pace with the volume and variety of potential threats. Automated multi-modal analysis (text, URL, image, audio, video, document) allows CERT-Army to handle significantly more incidents without proportional staffing increases.

3. **Intelligence Gap:** Manual analysis often misses Indicators of Compromise (IOCs) — malicious IPs, domains, file hashes — that are critical for proactive threat hunting. AI-powered extraction systematically identifies and catalogs these indicators.

## Existing Systems

Several incident response platforms exist, but they are not tailored to India's defence context:

| System | Description | Limitation |
|--------|-------------|------------|
| **CERT-In Portal** | India's national CERT incident reporting | Web form only; no AI analysis; no multi-modal input |
| **TheHive** | Open-source incident response platform | No built-in AI; requires manual analysis; complex deployment |
| **IBM QRadar** | Enterprise SIEM platform | Extremely expensive; not designed for incident submission by non-technical users |
| **Splunk SOAR** | Security orchestration and automation | High cost; US-centric; not suitable for defence personnel submission |
| **CrowdStrike Falcon** | Cloud-native endpoint protection | Endpoint-focused; not a reporting portal; no multi-modal submission |

## Limitations of Existing Systems

1. **No Multi-Modal Intake:** None support camera capture, audio recording, or video analysis directly in the browser
2. **No AI-Powered Auto-Classification:** Most require human analysts to classify and score incidents manually
3. **Not Designed for Non-Technical Users:** Defence personnel who encounter suspicious content need a simple, intuitive submission flow — not a SIEM dashboard
4. **No Guest/Anonymous Mode:** Existing platforms require authentication before reporting, creating friction
5. **Cost:** Enterprise solutions like IBM QRadar and CrowdStrike cost lakhs per year — prohibitive for many defence units
6. **Not India-Centric:** No platform is designed around Indian defence structures, CERT-Army protocols, or Hindi language support

## Proposed Solution

**Satark (सतर्क)** — an AI-powered cyber incident intelligence portal that solves all of the above limitations:

- **Multi-Modal AI Analysis:** 6 input types (text, URL, image, audio, video, document) analyzed by Gemini 3 Flash with structured JSON output
- **Zero-Friction Submission:** Guest mode allows anonymous incident reporting — no login required
- **Automated Intelligence:** AI classifies threats, scores severity (0–100), extracts IOCs, and generates mitigation playbooks — all in under 15 seconds
- **Defence-Ready Design:** Role-based access (guest → analyst → admin), complete audit trails, and a light-mode professional aesthetic suitable for government use
- **Cost-Effective:** Built with open-source technologies and deployed on Google Cloud Run's pay-per-use model
- **Camera & Microphone Integration:** Defence personnel can capture evidence directly from their browser

---

**[← Home](Home)** | **[Objectives & Scope →](Objectives-and-Scope)**
