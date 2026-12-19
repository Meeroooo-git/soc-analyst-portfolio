# Investigation Report: Suspicious Web Scan

> **Disclaimer:** Simulated lab report using a documentation IP (`198.51.100.40`) and synthetic evidence. No real organizational data, logs, or credentials are included.

## Summary
The web server received a rapid sequence of requests targeting administrative and sensitive paths from a single source. The request rate and path diversity indicate automated scanning rather than normal user traffic.

| Field | Value |
| :--- | :--- |
| **Severity** | Medium |
| **Status** | Closed |
| **Analyst** | Tier-1 Portfolio (Lab Simulation) |
| **MITRE ATT&CK** | T1595.002 (Active Scanning: Vulnerability Scanning) |
| **Related Rule** | `DET-002` (Rapid Web / API 404 Burst) |

## Scope
* **Source IP:** `198.51.100.40` (RFC 5737 documentation range)
* **Target:** `lab-web-01`
* **Observed Window:** 8 minutes (14:20:02–14:27:30 UTC)
* **Distinct Paths Requested:** 42

## Timeline
| Time (UTC) | Evidence |
| :--- | :--- |
| `14:20:02` | First `/admin` path request observed |
| `14:21:18` | Repeated `404` responses for uncommon/sensitive paths |
| `14:23:05` | Detection threshold crossed |
| `14:24:00` | Source rate-limited at the gateway/edge |
| `14:27:30` | Window closed; no successful unauthorized access observed |

## Sample Evidence (Sanitized)
```text
198.51.100.40 - - [14:20:02 +0000] "GET /admin HTTP/1.1" 404 162 "-" "lab-scanner/1.0"
198.51.100.40 - - [14:21:18 +0000] "GET /.env HTTP/1.1" 404 162 "-" "lab-scanner/1.0"
198.51.100.40 - - [14:24:05 +0000] "GET /api/v1/debug HTTP/1.1" 429 128 "-" "lab-scanner/1.0"
```

## Assessment
The request sequence and path diversity match automated vulnerability discovery. Responses were predominantly `404` or `403`, with `429` after rate limiting kicked in. No `200` responses on protected routes, authentication bypasses, or follow-on payload execution were observed.

* **Disposition:** True Positive — Reconnaissance Only (No Exploitation)

## Recommended Response
* **Containment:** Maintain rate limiting at the application gateway/WAF; block persistent offending IPs where policy permits.
* **Exposure Check:** Confirm probed paths (such as `/admin`, `/.env`, and internal API routes) are not publicly exposed or leaking stack traces.
* **Follow-Up Hunt:** Review edge, WAF, and application logs for any `200`/`206` responses or secondary source IPs from the same subnet.
