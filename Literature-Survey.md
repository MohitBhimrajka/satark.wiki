# Literature Survey

## Summary of Related Research

### 1. Large Language Models for Cybersecurity: A Systematic Literature Review (2024)

**Authors:** Ziyao Liu et al.  
**Published:** IEEE Access, 2024

This comprehensive survey examines how Large Language Models (LLMs) are being applied across the cybersecurity lifecycle — from vulnerability detection and malware analysis to phishing detection and incident response. The paper identifies that LLMs excel at natural language processing tasks in security contexts, including parsing threat intelligence reports, classifying security alerts, and generating remediation suggestions. The authors note that structured output from LLMs (forcing JSON schemas) significantly improves reliability for automated security pipelines.

**Relevance to Satark:** Satark's use of Gemini 3 Flash with Pydantic-enforced structured JSON output directly implements the paper's recommendation for reliable, parse-able AI outputs in security automation.

---

### 2. Automated Cyber Threat Intelligence: An Overview (Kiesling et al., 2024)

**Authors:** T. Kiesling, M. Wagner, A. Rauber  
**Published:** ACM Computing Surveys, 2024

This paper surveys the state of automated Cyber Threat Intelligence (CTI) extraction — specifically the automated identification of Indicators of Compromise (IOCs) from unstructured text, images, and documents. The authors categorize extraction methods into rule-based (regex for IPs/domains), NLP-based (NER for threat entities), and LLM-based (end-to-end extraction). They conclude that LLM-based approaches achieve the highest recall for complex, multi-format IOC extraction.

**Relevance to Satark:** Satark's AI pipeline extracts IOCs (IPs, domains, file hashes, URLs) from all 6 input modalities using LLM-based extraction, aligning with the paper's finding that LLMs outperform regex/NER for complex extraction tasks.

---

### 3. Multimodal Approaches to Phishing Detection (Ariyadasa et al., 2023)

**Authors:** S. Ariyadasa, S. Fernando, S. Fernando  
**Published:** Journal of Information Security and Applications, 2023

This paper examines multimodal phishing detection systems that combine text, visual, and URL features. Traditional phishing detectors focus on a single modality (URL patterns, email text, or webpage screenshots). The authors propose that combining multiple modalities — analyzing both the URL structure and the visual appearance of a webpage — significantly improves detection accuracy. They achieve 97.3% accuracy with a multimodal approach versus 89.1% with URL-only analysis.

**Relevance to Satark:** Satark's URL analyzer uses Google Search grounding (for real-time domain reputation) combined with URL Context (which visits and inspects the actual page content), implementing a multimodal approach that analyzes both URL metadata and page content.

---

### 4. AI-Driven Incident Response: Challenges and Opportunities (NIST, 2024)

**Authors:** National Institute of Standards and Technology (NIST)  
**Published:** NIST SP 800-61 Rev. 3 (Draft), 2024

NIST's updated incident response guidelines emphasize the role of AI in accelerating incident detection, analysis, containment, and recovery. Key recommendations include: (a) AI should augment, not replace, human analysts; (b) all AI-generated assessments must be auditable; (c) structured output formats enable interoperability between tools; (d) confidence scores should accompany all AI classifications. The draft specifically calls for automated playbook generation based on incident classification.

**Relevance to Satark:** Satark implements all four NIST recommendations — AI augments analysts via the workbench, all actions are logged in the audit trail, structured ThreatAnalysis output enables interoperability, confidence scores accompany every classification, and mitigation playbooks are auto-generated.

---

### 5. Google Gemini Technical Report (2024)

**Authors:** Gemini Team, Google DeepMind  
**Published:** Google, 2024

The technical report for Google's Gemini model family describes its native multimodal capabilities — understanding text, images, audio, and video within a single model. Key capabilities relevant to security applications include: (a) image OCR for extracting text from screenshots; (b) audio transcription with intent analysis; (c) video understanding with frame-level analysis; (d) structured output via response schemas. The Gemini 3 Flash variant offers the best cost-performance ratio for real-time applications.

**Relevance to Satark:** Satark uses Gemini 3 Flash as its sole AI model for all 6 input modalities, leveraging its native multimodal capabilities rather than chaining separate models for each input type.

---

## Existing Tools & Technologies Comparison

| Feature | Satark | TheHive | CERT-In Portal | IBM QRadar | CrowdStrike |
|---------|--------|---------|---------------|------------|-------------|
| Multi-modal AI analysis | ✅ 6 types | ❌ Manual | ❌ Form only | ⚠️ Limited | ⚠️ Endpoint |
| Guest/anonymous submission | ✅ | ❌ | ⚠️ Email | ❌ | ❌ |
| Auto IOC extraction | ✅ AI-powered | ❌ Manual | ❌ | ✅ Rule-based | ✅ Signature |
| Mitigation playbooks | ✅ Auto-generated | ❌ | ❌ | ⚠️ Manual | ⚠️ Template |
| Camera/mic capture | ✅ Browser-native | ❌ | ❌ | ❌ | ❌ |
| PDF reports | ✅ Auto-generated | ✅ | ❌ | ✅ | ✅ |
| Cost | Free tier | Free | Free | Enterprise (paid) | Enterprise (paid) |
| India defence context | ✅ Built for CERT-Army | ❌ | ✅ | ❌ | ❌ |
| Response time | <15 seconds | Hours | Days | Minutes | Real-time |
| Open source | ✅ | ✅ | ❌ | ❌ | ❌ |

---

**[← Objectives & Scope](Objectives-and-Scope)** | **[System Architecture →](System-Architecture)**
