# Home Lab

## Objectives

- Centralize Windows and Linux security telemetry.
- Practice alert triage, investigation, and response.
- Validate detections in Wazuh, Splunk, and Microsoft Sentinel.

## Architecture

```text
Windows workstation  ─┐
Linux server          ─┼─ Wazuh agents ──> Wazuh manager/indexer ──> Wazuh dashboard
Simulated attacker    ─┘

Windows/Linux logs ──> SIEM normalization ──> Detection content ──> Analyst workflow
```

## Components

| Component | Purpose |
|---|---|
| Wazuh manager | Receives events and evaluates rules |
| Wazuh indexer | Stores and searches security data |
| Wazuh dashboard | Alert review and visualization |
| Windows endpoint | Authentication and process telemetry |
| Linux server | SSH, sudo, and system audit telemetry |
| Simulated attacker | Generates controlled test activity |

## Deployment notes

See [Wazuh deployment notes](wazuh-deployment-notes.md).

## Evidence guidance

Use the `screenshots/` directory for redacted dashboard views. Remove usernames, hostnames, public IPs, and credentials that are not needed for the portfolio narrative.
