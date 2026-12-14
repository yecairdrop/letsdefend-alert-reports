# SOC114 - Malicious Attachment Detected - Phishing Alert

**Date:** alert 2021-01-31 15:48 / endpoint activity 2023-05-31 / investigated 2026-12-14
**Analyst:** Yakup Efe Çelebi
**Severity:** High
**Verdict: TRUE POSITIVE** *(delivered, opened, C2 contact, credential harvesting — containment applied)*

## 1. Alert Summary
Exchange alert: phishing mail with subject **"Invoice"** sent from `accounting@cmail.carleton.ca`
(SMTP IP: `49.234.43[.]39`) to `richard@letsdefend.io`. **Device Action: Allowed** — the mail
reached the user's mailbox. MITRE: T1598.001.

## 2. Hypothesis
Invoice-themed phishing carrying a malicious attachment; if opened, expect malware execution
on Richard's host, outbound C2 traffic and post-exploitation activity.

## 3. Investigation & Evidence
- **Email Security:** mail contains an attachment; hash lookup on VirusTotal / Hybrid Analysis
  → **malicious** (never opened locally).
- **Delivery:** Device Action **Allowed** + Exchange log (49.234.43[.]39 → 172.16.20.3:25) → **Delivered**.
- **Execution evidence — three independent sources correlated on 2023-05-31:**

| Time | Source | Event |
|---|---|---|
| 09:15:46 | EDR process | chrome.exe — user opens the mail/attachment |
| 09:16:23 | EDR process | **cmd.exe** spawned |
| 09:16:43 | **Proxy log** | **172.16.17.89 → 140.82.121[.]3:443** — victim host connects out (C2 of the malicious file) |
| 09:17:24 | EDR process | **LaZagne.exe** — known credential-harvesting tool executed |

Minutes apart: open → command shell → C2 connection → password harvesting. Timestamps
corroborate each other across mail, network and endpoint telemetry.

## 4. Scope & Containment
Single victim host (RichardPRD / 172.16.17.89). **Host contained via EDR.**

## 5. Kill Chain / MITRE
Delivery → Exploitation → Installation → **C2** → **Actions on Objectives** (credential theft) — full chain.
MITRE: T1598.001 (Phishing for Information: Spearphishing Attachment), credential access via LaZagne (T1555/T1003 family).

## 6. Verdict & Rationale
**True Positive.** Malicious attachment delivered AND executed; C2 traffic and credential
harvesting observed. (Playbook: Delivered → Opened → TP; success rate 100%.)

## 7. Actions / Recommendations
- Containment (done) · block C2 IP 140.82.121[.]3 and sender/SMTP IP at gateway
- **Reset ALL credentials of the user** — LaZagne ran, assume passwords compromised
- Purge mail from all mailboxes; hunt for the same hash/C2 on other hosts
