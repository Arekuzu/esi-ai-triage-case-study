# ESI AI Triage Assistant — Case Study & Architecture

> **Production link:** [esi.enfermero.cl](https://esi.enfermero.cl)  
> *This repository is a **Case Study & Architecture Overview** only. Proprietary prompts, API credentials, and private backend source code are excluded.*

---

## Problem Statement
Emergency Department triage based on the **Emergency Severity Index (ESI levels 1–5)** requires fast, consistent clinical reasoning under intense demand. Junior clinicians and students often struggle to structure rapid risk stratification (life-saving intervention need, high-risk situation, expected resource utilization) while keeping a clear audit trail of why a level was assigned.

## Solution
The **ESI AI Triage Assistant** guides users through a structured ESI 1–5 decision flow:
- **Guided Clinical Questioning:** Asks targeted follow-up questions aligned with real ER triage logic.
- **Structured Classification & Rationale:** Presents the suggested ESI level (1–5) alongside the clinical justification.
- **Audit Trail:** Records structured decision steps for traceability and educational review.
- **Multi-Provider LLM Resilience:** Shares the same latency-ranked failover gateway used by NurseCopilot (see [`llm-clinical-gateway`](https://github.com/Arekuzu/llm-clinical-gateway)).

## Real-World Traction
- **1,850+** web queries recorded on `esi.enfermero.cl`
- **500+** Android downloads (per developer CV)
- **5★** rating across published health apps

---

## Triage Decision Architecture

```mermaid
flowchart TD
    A["Chief Complaint / Synthetic Case"] --> B["Guided ESI Clinical Flow"]
    B --> C{"Level 1: Immediate Life-Saving Intervention?"}
    C -- Yes --> L1["ESI 1 — Resuscitation"]
    C -- No --> D{"Level 2: High-Risk / Altered / Severe Pain?"}
    D -- Yes --> L2["ESI 2 — Emergent"]
    D -- No --> E["Resource Estimation + Vital Signs Check"]
    E --> L35["ESI 3 / 4 / 5"]
    L1 & L2 & L35 --> GW["PHP Backend + Multi-Provider LLM Gateway"]
    GW --> AUD["Structured Rationale & Audit Record"]
```

---

## Stack & Key Trade-offs
- **Frontend:** Vanilla HTML5, CSS3, responsive mobile-first layout
- **Backend:** PHP REST/AJAX endpoints, JSON configuration, dynamic provider benchmark (`api_config.json`)
- **Observability:** Failover alerts dispatched when backup providers take over
- **Safety & Privacy:** Educational/decision-support framing, no patient-identifiable data required, privacy practices aligned with **Chilean Law 21.719** and **HIPAA** principles.

## Screenshots

| Triage C2 + Vital Signs Alert | Guided Follow-Up Questions | Local Audit & Statistics |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-esi-c2-vital-signs-alert.jpeg" width="240" alt="ESI 2 Emergencia with SpO2 and HR alerts" /> | <img src="docs/screenshots/02-guided-follow-up-questions.jpeg" width="240" alt="Guided A.L.E.X. clinical follow-up questions" /> | <img src="docs/screenshots/03-local-statistics-audit.jpeg" width="240" alt="C1-C5 distribution and recent consultations log" /> |

| Camera & Voice Controls | Local Data Cleanup (Privacy) |
| :---: | :---: |
| <img src="docs/screenshots/04-privacy-biometrics-settings.jpeg" width="240" alt="Optional biometrics and voice input toggles" /> | <img src="docs/screenshots/05-device-data-cleanup.jpeg" width="240" alt="Granular local conversation, stats, and biometrics wipe" /> |

*All captures use synthetic test inputs with no identifiable patient data (PHI).*

---

## Author
**Alex Arroyo Rifo** — ER/ICU Nurse (15+ yrs) & HealthTech Full-Stack / Mobile Engineer  
[enfermero.cl](https://enfermero.cl) · [Google Play](https://play.google.com/store/apps/dev?id=4766032405470267239&hl=es_419)
