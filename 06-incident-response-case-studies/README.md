# 06 — Incident Response Case Studies

End-to-end incident response walkthrough structured around the **NIST SP 800-61** lifecycle (*Preparation, Detection & Analysis, Containment, Eradication, Recovery, and Lessons Learned*).

> **Disclaimer:** All hostnames, IP addresses (`198.51.100.x`, `192.168.56.x`), accounts, and log events in this case study are **100% simulated** for portfolio demonstration. No real organizational data is included.

---

## Case Study IR-002: Compromised Credential / Unauthorized SSH Login on Backend Server

| Field | Details |
| :--- | :--- |
| **Case ID** | IR-002 |
| **Scenario** | Failed SSH brute-force burst followed by a successful login from an untrusted external IP |
| **Affected Host** | `lab-backend-01` (`192.168.56.102`) |
| **MITRE ATT&CK** | T1110.001 (Brute Force) → T1078 (Valid Accounts) |
| **Severity** | High (Escalated to Tier-2 / Incident Response) |
| **Status** | Closed — Contained, Eradicated & Recovered |

---

### 1. Preparation
* Centralized Linux authentication and File Integrity Monitoring (FIM) logs forwarding to **Wazuh SIEM**.
* Automated email alerting configured for **Level 8+** severity events (`DET-001` triggers at **Level 10** for SSH brute-force bursts).
* Documented escalation contacts and known engineering IP ranges / deployment schedules for quick verification.

---

### 2. Detection & Analysis
* **Alert Triggered:** Wazuh Rule `100101` (`DET-001`) fired at `02:14:22 UTC` after 8 failed SSH attempts against `deploy-svc` from `198.51.100.88`.
* **Why It Escalated:** Two minutes later (`02:16:09 UTC`), `auth.log` recorded an **`Accepted password`** login for `deploy-svc` from the exact same external IP—followed by a File Integrity Monitoring alert on `/etc/ssh/sshd_config` (`DET-003`).
* **Verification:**
  * Cross-checked timestamps against the team's GitHub commits and deployment schedule — **no authorized change window matched `02:16 UTC`**.
  * Confirmed `198.51.100.88` did not belong to any approved VPN, bastion, or engineering network.
* **Verdict:** **True Positive — Confirmed Unauthorized Access.**

#### Key Timeline (UTC)
| Time | Event |
| :--- | :--- |
| `02:14:04` | First failed SSH login for `deploy-svc` from `198.51.100.88` |
| `02:14:22` | `DET-001` alert fired (8 failures in < 60s) |
| `02:16:09` | **Successful SSH login** (`Accepted password`) for `deploy-svc` from `198.51.100.88` |
| `02:17:41` | `DET-003` FIM alert triggered: modification to `/etc/ssh/sshd_config` |
| `02:20:00` | Tier-1 escalated to Incident Response; containment initiated |

---

### 3. Containment
* **Short-Term:**
  * Blocked `198.51.100.88` immediately at the cloud firewall / security group.
  * Terminated active SSH sessions for `deploy-svc` on `lab-backend-01`.
  * Temporarily locked the `deploy-svc` account to prevent re-entry while preserving forensic logs.
* **Evidence Preservation:** Exported relevant `auth.log`, Wazuh alert JSON, and FIM diff snapshots before modifying the host.

---

### 4. Eradication
* **Root Cause:** Password-based SSH authentication was still enabled on a publicly reachable endpoint, and `deploy-svc` used a weak, reusable password.
* **Cleanup Actions:**
  * Reverted the unauthorized modification to `/etc/ssh/sshd_config`.
  * Checked `~/.ssh/authorized_keys`, `crontab`, and `/etc/passwd` for newly added persistence accounts or SSH keys — none found.
  * Rotated credentials for `deploy-svc` and any secrets/tokens stored on `lab-backend-01`.

---

### 5. Recovery
* Disabled password authentication (`PasswordAuthentication no`) and root SSH login (`PermitRootLogin no`).
* Restricted SSH port `22/TCP` strictly to the approved VPN/bastion CIDR.
* Restored service connectivity and monitored `lab-backend-01` closely for **48 hours** for repeated login attempts or unexpected FIM alerts.

---

### 6. Lessons Learned
1. **Alert Correlation Saves Time:** Watching failed logins alone creates noise—correlating `Failed` → `Accepted` → `FIM change` (`DET-001` + `DET-003`) immediately separated a true incident from routine scans.
2. **Replace Shared Accounts Where Possible:** Shared service accounts simplify setup, but individual named accounts + SSH keys make attribution, revocation, and auditing far faster during an incident.
3. **Defense-in-Depth:** Key-only SSH + IP allowlisting prevents brute-force compromise even if a scanner discovers the host.
