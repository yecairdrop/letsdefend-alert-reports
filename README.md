# LetsDefend SOC Alert Investigation Reports

Hands-on **Tier 1 SOC Analyst** practice: investigation writeups for SOC alerts
I triaged on the [LetsDefend](https://letsdefend.io) platform.

Every writeup documents the investigation method rather than the result:
what the alert showed, the questions I set out to answer, which logs and tools
I used and why, and what I learned.

## Reports

| # | Alert / Challenge | Category | Investigation focus | Writeup |
|---|---|---|---|---|
| 1 | SOC141 - Phishing URL Detected | Phishing / Proxy | Proxy vs mail logs, sandbox analysis, scoping | [Read](reports/SOC141-phishing-url-detected.md) |
| 2 | SOC140 - Phishing Mail Detected - Suspicious Task Scheduler | Phishing / Exchange | Attachment hash analysis, delivery check | [Read](reports/SOC140-phishing-mail-suspicious-task-scheduler.md) |
| 3 | SOC114 - Malicious Attachment Detected | Phishing / Exchange | Three-source timeline (mail, proxy, endpoint) | [Read](reports/SOC114-malicious-attachment-detected.md) |
| 4 | SOC120 - Phishing Mail Detected - Internal to Internal | Phishing / Exchange | Mail content and sending-path review | [Read](reports/SOC120-phishing-mail-internal-to-internal.md) |
| 5 | Challenge: Phishing Email | Email header & URL analysis | Header reading, SPF, domain vs full-URL lookup (5/5) | [Read](reports/challenge-phishing-email.md) |
| 6 | SOC165 - Possible SQL Injection Payload Detected | Web Attack / SQLi | Payload decoding, response-size analysis | [Read](reports/SOC165-possible-sql-injection-payload-detected.md) |
| 7 | SOC166 - Javascript Code Detected in Requested URL | Web Attack / XSS | Reflection check, victim-side traffic search | [Read](reports/SOC166-javascript-code-detected-in-requested-url.md) |
| 8 | SOC167 - LS Command Detected in Requested URL | Web Attack / Command Injection rule | Match-context check, source traffic review | [Read](reports/SOC167-ls-command-detected-in-requested-url.md) |
| 9 | SOC168 - Whoami Command Detected in Request Body | Web Attack / Command Injection | POST body reading, web log vs command history | [Read](reports/SOC168-whoami-command-detected-in-request-body.md) |
| 10 | SOC169 - Possible IDOR Attack Detected | Web Attack / IDOR | Behavioral pattern, per-ID response comparison | [Read](reports/SOC169-possible-idor-attack-detected.md) |
| 11 | SOC170 - Passwd Found in Requested URL - Possible LFI Attack | Web Attack / LFI | Traversal path reading, response check | [Read](reports/SOC170-passwd-found-in-requested-url.md) |
| 12 | Challenge: Http Basic Auth | PCAP analysis / Wireshark | Header-driven display filters (7/7) | [Read](reports/challenge-http-basic-auth.md) |
| 13 | Challenge: Investigate Web Attack | Access log analysis / Multi-stage web attack | Stage boundaries, baseline vs differing responses (7/7) | [Read](reports/challenge-investigate-web-attack.md) |
| 14 | SOC282 - Phishing Alert - Deceptive Mail Detected | Phishing / Exchange | Process tree and parent-child reading, hash from EDR, user vs program attribution | [Read](reports/SOC282-phishing-alert-deceptive-mail-detected.md) |
| 15 | SOC104 - Malware Detected | Malware | Hash reputation reading, separating sandbox noise from infrastructure, working without endpoint visibility | [Read](reports/SOC104-malware-detected.md) |
| 16 | SOC109 - Emotet Malware Detected | Malware | Reading document-borne malware in layers, download sites vs C2, sorting log entries by direction and date | [Read](reports/SOC109-emotet-malware-detected.md) |

All sixteen were investigated and closed on the platform. The writeups describe
**how** each one was investigated. Verdicts, playbook answers and challenge
answers are deliberately left out, so nothing here works as an answer key.

*(Updated with every new investigation.)*

## Methodology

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

## Tooling

**Platform:** LetsDefend SIEM (Monitoring) · Log Management · EDR (Endpoint
Security) · Case Management · Threat Intel · Sandbox

**External:** VirusTotal · Hybrid Analysis · AbuseIPDB · MXToolbox · Cisco Talos

## Note

All investigations are performed in LetsDefend's simulated SOC environment for
training purposes. Malicious indicators in reports are defanged (`hxxp`, `[.]`).
