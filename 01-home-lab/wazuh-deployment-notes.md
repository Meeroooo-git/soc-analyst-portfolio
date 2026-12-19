# Wazuh Deployment Notes

## Agent setup

1. Install a Wazuh agent on each monitored endpoint.
2. Configure the agent to communicate with the manager address.
3. Enroll or validate the agent enrollment key.
4. Confirm the agent appears active in the Wazuh dashboard.
5. Generate test events and verify ingestion.

## Linux SSH monitoring

Verify that authentication logs are collected and mapped to `auth` or `syslog` events. Test valid and invalid SSH authentication attempts, then confirm that failed-login fields are populated.

## Windows monitoring

Enable relevant Security event logging and confirm collection of:

- 4624 - successful logon
- 4625 - failed logon
- 4672 - special privileges assigned
- 4688 - process creation
- 7045 - service installation

## Dashboard checks

After ingestion:

- Filter by agent name and verify recent timestamps.
- Inspect one clean event and one alert event.
- Confirm rule ID, level, description, and source fields.
- Export only redacted evidence for screenshots.

## Lessons learned

- Confirm time synchronization before correlating events across hosts.
- Prefer stable agent IDs and host names over manual host matching.
- Test detections with controlled data before relying on them for triage.
- Retain original log fields for repeatable queries and evidence review.
