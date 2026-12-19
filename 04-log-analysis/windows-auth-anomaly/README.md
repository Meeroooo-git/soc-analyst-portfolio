# Windows Authentication Anomaly

## Scenario

A Windows account records failed logons followed by a successful logon from an uncommon workstation. The case requires verification before classification.

## Relevant events

| Event ID | Use |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Special privileges assigned |
| 4688 | Process creation |
| 4776 | Domain credential validation |

## Sample query

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID in (4624, 4625)
| summarize
    Failed=countif(EventID == 4625),
    Successful=countif(EventID == 4624),
    Hosts=make_set(Computer, 20),
    SourceIPs=make_set(IpAddress, 20)
  by TargetUserName
| where Failed >= 5 and Successful >= 1
```

## Analyst questions

1. Is the source host authorized for the account and logon type?
2. Did the success occur immediately after a failure burst?
3. Did privileged access or unusual process creation follow?
4. Did the user confirm the activity?
5. Is there a known password reset or VPN change?

## Decision framework

- **False positive:** Activity matches documented administration or a verified user action.
- **Suspicious:** Source or timing is uncommon and lacks an owner.
- **Incident:** Unapproved access is confirmed or followed by malicious activity.

---

## Additional Lab Scenarios
* **[Windows Authentication Anomaly (4624/4625)](./windows-auth-anomaly/README.md)** — KQL hunting query and triage framework for failed logon bursts followed by a successful login from an uncommon workstation.

