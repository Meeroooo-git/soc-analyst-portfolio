# SOC Analyst Portfolio

A practical portfolio demonstrating detection engineering, investigation, log analysis, phishing triage, incident response, and security operations workflows.

> **Scope:** Examples use sanitized, simulated data and are for defensive training purposes.

## Executive summary

This portfolio shows how to move from telemetry collection to a defensible security decision:

1. **Collect:** Centralize endpoint, authentication, network, and application telemetry.
2. **Detect:** Build and translate detections across Wazuh, Splunk SPL, and Microsoft Sentinel KQL.
3. **Investigate:** Establish scope, timeline, evidence, and likely root cause.
4. **Respond:** Contain risk, preserve evidence, eradicate threats, and document recovery.
5. **Improve:** Feed findings back into rules, controls, and operational playbooks.

## Skills matrix

| Capability | Evidence in this portfolio |
|---|---|
| SIEM operations | Wazuh deployment, detection rule translation, SPL and KQL |
| Endpoint security | Windows authentication anomaly analysis and Wazuh agent notes |
| Threat detection | Brute-force, web scanning, credential harvesting, and privilege escalation |
| Incident investigation | SSH brute-force report and suspicious web scan report |
| Email security | Phishing triage and credential-harvest analysis |
| Incident response | Containment, eradication, recovery, and lessons-learned case study |
| Process discipline | Repeatable triage playbooks and documented evidence handling |

## Portfolio index

| Section | Focus |
|---|---|
| [01 - Home Lab](01-home-lab/README.md) | Lab architecture, tools, and deployment |
| [02 - Detection Rules](02-detection-rules/README.md) | ATT&CK-mapped detections and SIEM translations |
| [03 - Investigation Reports](03-investigation-reports/README.md) | Alert-to-evidence investigation write-ups |
| [04 - Log Analysis](04-log-analysis/README.md) | Authentication and endpoint log analysis |
| [05 - Phishing Analysis](05-phishing-analysis/README.md) | Mail, URL, attachment, and identity triage |
| [06 - Incident Response](06-incident-response-case-studies/README.md) | Full lifecycle response case studies |
| [07 - Detection Playbooks](07-detection-playbooks/README.md) | Operational response procedures |

## Recommended review order

1. Start with the [home lab](01-home-lab/README.md).
2. Review the [detection index](02-detection-rules/README.md).
3. Follow an [SSH brute-force investigation](03-investigation-reports/01-brute-force-ssh.md).
4. Compare the [brute-force playbook](07-detection-playbooks/playbook-brute-force.md) with its investigation.
