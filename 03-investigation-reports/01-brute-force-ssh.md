# Investigation Report: SSH Brute Force

## Summary

An external source generated repeated SSH authentication failures against a Linux host over a short time window. The activity is consistent with automated password guessing.

**Severity:** Medium
**Status:** Closed
**Analyst:** Portfolio example
**Environment:** Isolated home lab

## Scope

- Source IP: `203.0.113.25` (documentation range)
- Target: `lab-linux-01`
- Observed window: 12 minutes
- Total failed attempts: 18
- Accounts targeted: `root`, `ubuntu`, `svc_backup`

## Timeline

| Time (UTC) | Evidence |
|---|---|
| 10:02:10 | First failed SSH login recorded |
| 10:08:44 | 10-failure threshold crossed |
| 10:10:00 | Alert assigned for triage |
| 10:13:26 | Source blocked at the lab firewall |
| 10:14:10 | Review confirmed no successful logon |

## Evidence

- Repeated failed-password events from one source.
- No 4xx-to-5xx application anomaly or lateral movement observed.
- One successful SSH session by the target account outside the alert window was verified as expected.
- No process, sudo, or file-integrity alert followed the source activity.

## Assessment

The source attempted password guessing against multiple accounts. No compromise was identified because no authentication succeeded and no post-login activity was observed.

**Disposition:** Malicious reconnaissance / account-credential attack attempt.

## Containment and response

1. Block the source IP at the host and network boundary.
2. Verify the targeted accounts did not authenticate successfully.
3. Review SSH configuration and ensure root login is disabled.
4. Preserve relevant logs under incident retention controls.

## Recommendations

- Require key-based SSH authentication where possible.
- Disable direct root login.
- Alert on 10 failures across 5 minutes.
- Implement temporary blocking or rate limiting for repeated failures.
