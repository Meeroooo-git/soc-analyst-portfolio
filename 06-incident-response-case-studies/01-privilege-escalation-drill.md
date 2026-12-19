# Incident Response Case Study: Privilege Escalation Drill

## Scenario

During an authorized drill, a standard Windows account is used to create a local administrator account and a temporary service.

## Trigger

- Event 4720: local user account created
- Event 4732: user added to a privileged local group
- Event 7045: service installed
- ATT&CK: T1136.001 and T1543.003

## Objectives

1. Validate whether the activity is authorized.
2. Determine the account, host, and process responsible.
3. Contain affected access.
4. Recover services safely.
5. Record preventive improvements.

## Response actions

| Phase | Actions |
|---|---|
| Preparation | Event collection, central logs, escalation contacts |
| Detection | Correlate account, group, service, and process events |
| Analysis | Review parent process and approved change records |
| Containment | Disable unauthorized account and isolate host if needed |
| Eradication | Remove unauthorized account and service |
| Recovery | Restore service, rotate credentials, and verify monitoring |
| Lessons learned | Tune rules and restrict local administrator management |

## Evidence collection

- Preserve Security and System event logs.
- Record process command lines and parent process.
- Capture host configuration and group membership.
- Document timestamps and analyst actions.

## Lessons learned

- Privileged account changes need clear identity and change context.
- Endpoint and identity telemetry should be correlated in one timeline.
- Containment should avoid destroying volatile evidence.
