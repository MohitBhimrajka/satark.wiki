# Future Scope

## Possible Improvements

### 1. Fallback AI Model Chain
Implement automatic failover to Gemini 2.5 Flash or other models when the primary model (Gemini 3 Flash) is unavailable or returns errors. This ensures 24/7 analysis availability.

### 2. Real-Time WebSocket Notifications
Replace the current 2-second polling pattern with WebSocket-based push notifications for instant result delivery. This would also enable live dashboard updates without page refresh.

### 3. Multi-Language Support
Add Hindi and regional language support for:
- UI text and labels (i18n)
- AI analysis prompts (bilingual threat descriptions)
- PDF reports (Hindi version for defence personnel)

### 4. Incident Correlation Engine
Build a system that automatically detects related incidents — e.g., multiple reports about the same phishing domain, coordinated campaigns targeting specific units, or recurring IOCs across different submissions.

### 5. Threat Intelligence Feeds
Integrate external threat intelligence feeds (e.g., VirusTotal, AbuseIPDB, CERT-In advisories) to enrich AI analysis with known-threat databases, improving detection accuracy for previously cataloged threats.

## Extensions

### 6. Mobile Application (React Native)
Build a cross-platform mobile app enabling defence personnel to:
- Submit incidents directly from their phones
- Capture photos and audio in the field
- Receive push notifications on case updates

### 7. Automated Incident Response Playbooks
Go beyond mitigation *suggestions* to automated *actions*:
- Auto-block malicious domains in firewall rules
- Auto-quarantine suspicious files
- Auto-notify affected personnel

### 8. Analyst Feedback Loop
Implement a "Teach AI" mechanism where analyst corrections (e.g., reclassifying an incident from "safe" to "phishing") are used to refine future AI analyses, creating a continuously improving system.

### 9. PDF/STIX Report Export
Generate reports in STIX (Structured Threat Information Expression) format for interoperability with other CERT systems and SIEM platforms.

### 10. Geographic Threat Mapping
Implement IP geolocation to map incident origins on an interactive India map, enabling CERT-Army to identify geographic threat hotspots.

## Research Opportunities

1. **Fine-Tuning LLMs on Indian Defence Threat Data** — collecting and curating a dataset of India-specific cyber threats for domain-specific model adaptation
2. **Multimodal Threat Detection Accuracy Benchmarking** — comparing Gemini's threat detection performance across text, image, audio, and video modalities
3. **Automated Threat Campaign Clustering** — using unsupervised learning to group related incidents and identify coordinated attack campaigns
4. **AI Confidence Calibration** — studying the relationship between the AI's reported confidence score and its actual classification accuracy

---

**[← Challenges](Challenges)** | **[Conclusion →](Conclusion)**
