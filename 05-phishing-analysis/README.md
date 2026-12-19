# Phishing Analysis

## Triage workflow

1. Preserve the original message and headers.
2. Identify sender infrastructure and authentication results.
3. Extract and detonate or reputation-check indicators safely.
4. Search mail telemetry for delivery and recipient scope.
5. Correlate authentication and endpoint activity.
6. Contain and communicate, as appropriate.

# 05 — Phishing Email Analysis

A structured Tier-1 phishing triage documenting header inspection, authentication checks (`SPF`, `DKIM`, `DMARC`), IOC extraction, and remediation steps.

> **Disclaimer:** All email addresses, domains, URLs, and IP addresses in this case study are **100% simulated and defanged** (`hxxps://`, `[.]`) for safe portfolio demonstration. Do not visit or resolve any listed indicators outside an isolated analysis environment.

---

## 1. Case Summary
| Field | Details |
| :--- | :--- |
| **Case ID** | PHISH-001 |
| **Reported By** | Simulated End User |
| **Subject** | `URGENT: Password Expiration Notice — Action Required Within 2 Hours` |
| **MITRE ATT&CK** | T1566.002 — Phishing: Spearphishing Link |
| **Severity** | Medium–High |
| **Verdict** | **Malicious — Credential Harvesting Phishing** |

---

## 2. Raw Header Highlights (Sanitized)
```text
From: "IT Security Desk" <support@company-secure-login[.]example>
Reply-To: <helpdesk-verify@mail-relay-alerts[.]example>
To: user@example-org[.]internal
Date: Sat, 19 Dec 2026 09:18:44 +0000
Subject: URGENT: Password Expiration Notice — Action Required Within 2 Hours
Return-Path: <bounce@bulk-sender-node[.]example>
Received: from mail.bulk-sender-node[.]example (198.51.100.77)
    by mx.example-org[.]internal with ESMTP id a8f21k92
Authentication-Results: mx.example-org[.]internal;
    spf=fail (sender IP 198.51.100.77 is not authorized for company-secure-login[.]example);
    dkim=none (message not signed);
    dmarc=fail (p=none)
```

---

## 3. Header & Authentication Breakdown
| Check | Result | Analyst Note |
| :--- | :--- | :--- |
| **From vs. Reply-To** | **Mismatch** | Display claims IT Security (`company-secure-login[.]example`), but replies redirect to an unrelated external domain (`mail-relay-alerts[.]example`). |
| **Return-Path** | **Mismatch** | Bounces route to `bulk-sender-node[.]example`, which has no link to the claimed sender. |
| **SPF** | **`fail`** | Originating IP `198.51.100.77` is not authorized to send mail for the spoofed domain. |
| **DKIM** | **`none`** | No cryptographic signature present to verify message integrity. |
| **DMARC** | **`fail`** | Neither SPF nor DKIM aligned; policy `p=none` allowed the message through to the inbox. |

---

## 4. Body & URL Analysis (Social Engineering Indicators)
* **Urgency / Pressure:** Demands action *"within 2 hours"* to threaten account lockout—a classic phishing tactic designed to bypass critical thinking.
* **Generic Greeting:** Addressed generically (*"Dear Valued Employee"*) rather than by name.
* **Mismatched Link:** Button text reads `Reset Corporate Password`, while the underlying URL points to:
  * `hxxps://secure-portal-verify[.]example/login?user=victim`
* **Attachments:** None present (link-based credential harvesting).

---

## 5. Extracted IOCs (Defanged)
* **Sender IP:** `198.51.100.77`
* **Sender Address:** `support@company-secure-login[.]example`
* **Reply-To Address:** `helpdesk-verify@mail-relay-alerts[.]example`
* **Phishing Domain:** `secure-portal-verify[.]example`
* **Phishing URL:** `hxxps://secure-portal-verify[.]example/login`

---

## 6. Containment & Remediation Actions
1. **Email Removal:** Search mail gateway logs for identical `Message-ID`, sender domain, or URL and purge the message from any other recipient mailboxes.
2. **Block IOCs:** Block sender domains, originating IP (`198.51.100.77`), and phishing URL at the email gateway / web proxy / DNS filter.
3. **Verify Exposure:** Check proxy/firewall logs to confirm whether any internal user clicked `hxxps://secure-portal-verify[.]example/login`.
   * *If clicked:* Reset account credentials immediately, revoke active sessions/tokens, and verify MFA status.
4. **Preventive Recommendation:** Move DMARC policy from monitoring (`p=none`) toward enforcement (`p=quarantine` / `p=reject`) once legitimate mail flows are validated.
