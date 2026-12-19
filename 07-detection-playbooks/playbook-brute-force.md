# Playbook: Brute-Force Alert

## Trigger

- Multiple authentication failures in a short time window
- One source targeting one or many accounts

## Triage

1. Verify source, destination, protocol, and account scope.
2. Check for a successful authentication after failures.
3. Search for lateral movement or privileged activity.
4. Determine whether the source is known infrastructure or VPN egress.
5. Confirm whether the account belongs to a service or human user.

## Containment

- Block or rate-limit an externally untrusted source.
- Reset credentials for a confirmed compromised account.
- Revoke active sessions and invalidate API tokens.
- Preserve relevant logs before remediation.

## Escalation

Escalate when:

- Authentication succeeds following failures.
- Privileged or service accounts are involved.
- Multiple hosts are targeted.
- Post-login endpoint or network activity is suspicious.
