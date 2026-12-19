# Investigation Report: Suspicious Web Scan

## Summary

The web server received a rapid sequence of requests for administrative and sensitive paths from a single source. The pattern indicates automated scanning rather than normal application use.

**Severity:** Medium
**Status:** Closed
**Analyst:** Portfolio example

## Scope

- Source IP: `198.51.100.40` (documentation range)
- Target: `lab-web-01`
- Observed window: 8 minutes
- Distinct paths: 42

## Timeline

| Time (UTC) | Evidence |
|---|---|
| 14:20:02 | First `/admin` path request observed |
| 14:21:18 | Repeated 404 responses for uncommon paths |
| 14:23:05 | Detection threshold crossed |
| 14:24:00 | Source rate-limited |
| 14:27:30 | No successful unauthorized request identified |

## Assessment

The request sequence and path diversity are consistent with automated vulnerability discovery. Most responses were 404 or 403. No successful access or follow-on payload execution was identified.

**Disposition:** Benign-in-intent under lab scope; malicious reconnaissance.

## Response

- Rate-limit the source at the application gateway.
- Block persistent offending source where policy permits.
- Validate exposure of tested paths.
- Review application and edge logs for follow-on requests.
