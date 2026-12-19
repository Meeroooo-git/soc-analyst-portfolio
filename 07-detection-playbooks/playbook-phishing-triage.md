# Playbook: Phishing Triage

## Trigger

- User report
- Mail security alert
- Detection of suspicious URL or attachment

## Triage

1. Preserve message headers and original content.
2. Review SPF, DKIM, and DMARC results.
3. Extract domains, URLs, attachments, and hashes.
4. Search mail and web telemetry for delivery and recipient interaction.
5. Determine whether credentials or endpoint execution occurred.

## Containment

- Quarantine matching messages.
- Block confirmed malicious indicators.
- Reset credentials and revoke sessions for exposed users.
- Isolate endpoints for confirmed execution.
- Notify the security operations and identity teams.
