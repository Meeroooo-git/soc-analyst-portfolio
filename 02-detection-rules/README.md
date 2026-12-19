# Detection Rules

## Rule index

| Detection | Platform examples | MITRE ATT&CK |
|---|---|---|
| Multiple failed SSH logins | Wazuh XML, Splunk SPL, Sentinel KQL | T1110.001 - Password Guessing |
| Suspicious web scan | Wazuh XML, Splunk SPL, Sentinel KQL | T1595.002 - Active Scanning: Vulnerability Scanning |
| Windows privileged logon | Wazuh XML, Splunk SPL, Sentinel KQL | T1078 - Valid Accounts |
| Encoded PowerShell command | Splunk SPL, Sentinel KQL | T1059.001 - PowerShell |

## Translation conventions

- Normalize source IP, host, username, timestamp, and action fields.
- Preserve an original-event reference for analyst validation.
- Use time windows appropriate to the environment.
- Start with a low-noise threshold and tune against baseline behavior.

## Quality checklist

- [ ] Detection has a documented data source.
- [ ] Required fields are normalized or documented.
- [ ] ATT&CK technique is mapped accurately.
- [ ] Test cases cover true-positive and benign cases.
- [ ] Threshold and suppression rationale are recorded.
- [ ] Analyst response context is linked in a playbook.
