# Enterprise SIEM Deployment, Compliance Alignment & Alert Triage

> **Note:** This case study documents a sanitized, anonymized architecture and operational workflow modeled on a production-style fintech deployment. No real organizational data, IPs, credentials, or internal logs are included.

## 1. Objective & Business Context
A growing fintech environment needed to accomplish two goals simultaneously:
1. **Regulatory Alignment:** Meet financial/banking security controls (aligned with PCI-DSS and regional central bank cybersecurity guidelines) requiring centralized logging, monitoring, and incident alerting.
2. **System Hardening:** Improve visibility and defense across backend infrastructure and APIs within a startup-friendly budget.

## 2. Phase 1: SIEM Market Research & Tool Selection
Before deploying anything, I evaluated SIEM options across four criteria: **cost, open-source availability, compliance mapping (PCI-DSS), and ease of maintenance**.

| Evaluation Factor | Why Wazuh Was Selected |
| :--- | :--- |
| **Licensing & Cost** | 100% open source with no per-agent or per-GB ingestion fees |
| **Compliance Support** | Built-in PCI-DSS, GDPR, and regulatory control mapping dashboards |
| **Hardening & Visibility** | Combines FIM (File Integrity Monitoring), vulnerability detection, and log analysis in one stack |
| **Approval** | Presented comparison findings to management and secured approval to proceed with implementation |

## 3. Phase 2: Architecture & Deployment (2-Week Sprint)
Working alongside a senior software engineer in a **Google Cloud Platform (GCP)** environment, we deployed and tuned the SIEM stack from scratch over roughly two weeks:

```mermaid
flowchart LR
    A[Backend Server<br/>Wazuh Agent] -->|Logs & Telemetry| D[Wazuh Manager<br/>GCP Instance]
    B[API Server<br/>Wazuh Agent] -->|Logs & Telemetry| D
    C[Manager Self-Monitor<br/>Local Agent] -->|System Events| D
    D -->|Severity >= Level 8| E[Email Alert Pipeline<br/>Engineering Team]
```

* **Agents Deployed:** 3 total agents covering the **backend server**, **API server**, and the **Wazuh manager host** itself.
* **Feature Selection:** Prioritized monitoring modules directly mapped to compliance controls and the organization's internal **risk register**.
* **Access & Operations:** Managed with admin access across both GCP and the Wazuh dashboard.

## 4. Phase 3: Alert Pipeline & Testing
To prevent critical events from sitting unnoticed in a dashboard, we built an automated notification workflow:
* **Trigger Threshold:** Configured email alerts for **Level 8 and above** (signaling medium-to-high severity events such as unauthorized access attempts, critical config changes, or potential attacks).
* **Validation:** End-to-end tested email delivery until alerts reliably reached the engineering team's inbox.

## 5. Phase 4: Ongoing Alert Triage & False-Positive Analysis
Once live, I monitored incoming **Level 8+ alerts** to distinguish genuine threats from benign engineering activity:
* **Recurring Noise Pattern:** Deployments, code pushes, and commits periodically triggered high-severity alerts (e.g., file integrity or system state changes).
* **Triage Verification Process:** Cross-checked alert **timestamps and dates** against known team deployment/commit activity to confirm authorization before closing or tuning recurring alerts.
* **Operational Lesson (Shared Service Account):** Using a single shared service account for GCP and GitHub administrative actions simplified initial access management, though it highlighted an important future security tradeoff: **individual attribution and least-privilege separation** are easier to audit at scale.

## 6. Key Takeaways
* Translating compliance controls (PCI-DSS / central bank standards) into **concrete SIEM features** makes alert prioritization much clearer than turning everything on blindly.
* **Alert tuning is continuous**—testing email pipelines catches delivery bugs early, and correlating timestamps against deployment schedules keeps engineers from ignoring real alerts due to fatigue.
