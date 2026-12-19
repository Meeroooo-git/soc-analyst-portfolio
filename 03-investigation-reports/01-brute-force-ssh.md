# Investigation Report — IR-001: Simulated SSH Brute-Force Attempt

> **Note:** All IP addresses, hostnames, usernames, and logs in this report are **100% simulated** in an isolated lab environment. No real organizational data is included.

## 1. Alert Summary
| Field | Details |
| :--- | :--- |
| **Case ID** | IR-001 |
| **Alert Rule** | `DET-001` (Wazuh Rule `100101` — SSH Brute-Force: 5+ failures in 60s) |
| **Severity** | High (Level 10) |
| **MITRE ATT&CK** | T1110.001 — Brute Force: Password Guessing |
| **Target Host** | `lab-backend-01` (`192.168.56.102`) |
| **Source IP** | `192.168.56.101` (Isolated Lab Attacker VM) |
| **Verdict** | **True Positive — Blocked / Contained (No Compromise)** |

## 2. Timeline of Events (UTC)
* **14:02:11** — First failed SSH login for user `admin` from `192.168.56.101`.
* **14:02:14 – 14:02:29** — 4 additional failed attempts cycling through common usernames (`root`, `ubuntu`, `dev`, `test`).
* **14:02:30** — Wazuh Rule `100101` (`DET-001`) triggered at **Level 10** and generated alert notification.
* **14:03:05** — Alert picked up for Tier-1 triage.
* **14:04:10** — Verified no `Accepted password` or `Accepted publickey` events occurred from `192.168.56.101`.

## 3. Sample Log Evidence (Sanitized)
```text
Dec 19 14:02:11 lab-backend-01 sshd[2418]: Failed password for invalid user admin from 192.168.56.101 port 49122 ssh2
Dec 19 14:02:15 lab-backend-01 sshd[2420]: Failed password for root from 192.168.56.101 port 49124 ssh2
Dec 19 14:02:19 lab-backend-01 sshd[2422]: Failed password for invalid user ubuntu from 192.168.56.101 port 49128 ssh2
Dec 19 14:02:24 lab-backend-01 sshd[2425]: Failed password for invalid user dev from 192.168.56.101 port 49131 ssh2
Dec 19 14:02:29 lab-backend-01 sshd[2429]: Failed password for invalid user test from 192.168.56.101 port 49135 ssh2
```

## 4. Investigation Steps
1. **Validate the Alert:** Confirmed 5 consecutive `Failed password` events occurred within 18 seconds from the same source IP, matching `DET-001` logic.
2. **Check for Compromise:** Searched `auth.log` for any successful SSH logins (`Accepted password` / `Accepted publickey`) from `192.168.56.101` within ±30 minutes. **Result:** 0 successful logins.
3. **Check Source Context:** Confirmed `192.168.56.101` was not an authorized admin bastion, CI/CD runner, or scheduled automation host.
4. **Check Scope:** Queried other monitored hosts to confirm whether the source IP targeted additional servers (`api-01`, `wazuh-manager`). **Result:** Isolated to `lab-backend-01`.

## 5. Findings & Conclusion
* An automated credential-guessing attempt targeted SSH on `lab-backend-01`.
* **No account was compromised**—all attempts failed and no follow-on activity (privilege escalation, new accounts, or file changes) was observed.

## 6. Recommended Response & Hardening
* **Immediate Containment:** Block `192.168.56.101` at the host firewall / security group (or enable automated blocking via `fail2ban` / Wazuh active response).
* **Preventive Hardening:**
  * Disable password-based SSH authentication and enforce **SSH key-only auth** (`PasswordAuthentication no`).
  * Disable direct `root` SSH login (`PermitRootLogin no`).
  * Restrict SSH port `22/TCP` access to VPN/bastion IPs only.
