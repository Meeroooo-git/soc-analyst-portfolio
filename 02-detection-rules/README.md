# 02 — SIEM Detection Rules

Cross-platform detection rules mapped to **MITRE ATT&CK**. Each detection is implemented in **Wazuh XML**, **Splunk SPL**, and **Microsoft Sentinel KQL** to demonstrate vendor-agnostic detection logic.
I took 3 common threats—SSH brute-forcing, web/API scanning, and critical file changes—and wrote the detection logic for all three across Wazuh XML, Splunk SPL, and Microsoft Sentinel KQL, mapped to MITRE ATT&CK.

## Rule Index
| ID | Detection Name | MITRE ATT&CK | Wazuh XML | Splunk SPL | Sentinel KQL |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DET-001** | SSH Brute-Force Attempt | T1110.001 | [View](./wazuh-rules/det-001-ssh-brute-force.xml) | [View](./splunk-spl/det-001-ssh-brute-force.spl) | [View](./sentinel-kql/det-001-ssh-brute-force.kql) |
| **DET-002** | Rapid Web / API Recon (404 Burst) | T1595.001 | [View](./wazuh-rules/det-002-api-404-scan.xml) | [View](./splunk-spl/det-002-api-404-scan.spl) | [View](./sentinel-kql/det-002-api-404-scan.kql) |
| **DET-003** | Critical File Integrity Change | T1565.001 | [View](./wazuh-rules/det-003-fim-critical-change.xml) | [View](./splunk-spl/det-003-fim-critical-change.spl) | [View](./sentinel-kql/det-003-fim-critical-change.kql) |
