# LetsDefend SOC Alert Investigation Reports

Hands-on **Tier 1 SOC Analyst** practice: investigation writeups for SOC alerts
I triaged on the [LetsDefend](https://letsdefend.io) platform.

Every report documents the full investigation — not just the answer:
alert summary, hypothesis, evidence collected, kill chain / MITRE ATT&CK mapping,
verdict with rationale, and the response actions taken.

## 📂 Reports

| # | Alert | Category | Verdict | Report |
|---|-------|----------|---------|--------|
| 1 | SOC141 - Phishing URL Detected | Phishing / Proxy | ✅ True Positive | [Read](reports/SOC141-phishing-url-detected.md) |
| 2 | SOC140 - Phishing Mail Detected - Suspicious Task Scheduler | Phishing / Exchange | ✅ True Positive (blocked) | [Read](reports/SOC140-phishing-mail-suspicious-task-scheduler.md) |
| 3 | SOC114 - Malicious Attachment Detected | Phishing / Exchange | ✅ True Positive (executed, C2, contained) | [Read](reports/SOC114-malicious-attachment-detected.md) |
| 4 | SOC120 - Phishing Mail Detected - Internal to Internal | Phishing / Exchange | ❎ False Positive | [Read](reports/SOC120-phishing-mail-internal-to-internal.md) |
| 5 | Challenge: Phishing Email (German PayPal lure) | Email header & URL analysis | 🎣 Solved 5/5 (method writeup, no answer key) | [Read](reports/challenge-phishing-email.md) |
| 6 | SOC165 - Possible SQL Injection Payload Detected | Web Attack / SQLi | ✅ True Positive (unsuccessful) | [Read](reports/SOC165-possible-sql-injection-payload-detected.md) |
| 7 | SOC166 - Javascript Code Detected in Requested URL | Web Attack / XSS | ✅ True Positive (unsuccessful) | [Read](reports/SOC166-javascript-code-detected-in-requested-url.md) |
| 8 | SOC167 - LS Command Detected in Requested URL | Web Attack / Command Injection rule | ❎ False Positive | [Read](reports/SOC167-ls-command-detected-in-requested-url.md) |
| 9 | SOC168 - Whoami Command Detected in Request Body | Web Attack / Command Injection | ✅ True Positive (successful, escalated) | [Read](reports/SOC168-whoami-command-detected-in-request-body.md) |
| 10 | SOC169 - Possible IDOR Attack Detected | Web Attack / IDOR | ✅ True Positive (successful, escalated) | [Read](reports/SOC169-possible-idor-attack-detected.md) |
| 11 | SOC170 - Passwd Found in Requested URL - Possible LFI Attack | Web Attack / LFI | ✅ True Positive (unsuccessful) | [Read](reports/SOC170-passwd-found-in-requested-url.md) |
| 12 | Challenge: Http Basic Auth | PCAP analysis / Wireshark | 🔓 Solved 7/7 (method writeup, no answer key) | [Read](reports/challenge-http-basic-auth.md) |

*(Updated with every new investigation.)*

## 🔍 Methodology

Each alert is handled with the same 5-step triage discipline:

1. **Read** — understand the rule, extract who / what / where from the raw alert
2. **Hypothesize** — "if this is real, what must have happened?"
3. **Collect evidence** — log analysis (proxy, mail, OS), EDR process review,
   OSINT lookups (VirusTotal, AbuseIPDB, sandbox detonation) — IOCs are never
   opened locally, internal identifiers are never submitted to external services
4. **Decide** — True / False Positive, based on evidence only
5. **Report** — written so the next analyst can take over without asking questions

Closing checklist on every alert: *Did I over-trust VirusTotal? Did I cut the
sandbox short? Did I check for other victims? Did I check the scan date?*

## 🛠 Tooling

**Platform:** LetsDefend SIEM (Monitoring) · Log Management · EDR (Endpoint
Security) · Case Management · Threat Intel · Sandbox

**External:** VirusTotal · Hybrid Analysis · AbuseIPDB · MXToolbox · Cisco Talos

## ⚠️ Note

All investigations are performed in LetsDefend's simulated SOC environment for
training purposes. Malicious indicators in reports are defanged (`hxxp`, `[.]`).
