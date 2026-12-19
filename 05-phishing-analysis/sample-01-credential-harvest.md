# Phishing Analysis: Credential Harvest

## Summary

A simulated message claims that a mailbox password is about to expire and directs the recipient to a lookalike sign-in page.

**Disposition:** Malicious
**Severity:** High

## Indicator review

| Indicator | Finding |
|---|---|
| Display sender | `IT Support` |
| Envelope sender | `notification@example-phish.test` |
| Reply-to | External personal domain |
| SPF/DKIM/DMARC | SPF fail; DKIM missing; DMARC fail |
| Landing page | Lookalike login form with no verified brand domain |

## Scope

Search mail telemetry for:

- Sender address and domain
- Subject and message-ID
- URLs and extracted root domains
- Attachment hashes, if present

Recommended fields:

- Recipients
- Delivery action
- Read/open status
- User clicks
- Authentication events after the message

## Response

1. Quarantine matching messages.
2. Block sender, domain, and URL indicators by policy.
3. Reset credentials for any user who entered information.
4. Revoke active sessions and review MFA activity.
5. Search for reuse or follow-on activity.
