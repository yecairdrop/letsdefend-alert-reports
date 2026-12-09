# EventID 82 - SOC140 - Phishing Mail Detected - Suspicious Task Scheduler

**Date:** 2021-03-21 12:26:57 (alert) / investigated 2026-12-09
**Analyst:** Yakup Efe Çelebi
**Severity:** Medium
**Verdict: TRUE POSITIVE** *(malicious mail blocked at gateway — not delivered)*

## 1. Alert Summary

Exchange (mail gateway) alert: a phishing email with the subject **"COVID19 Vaccine"**
was sent from `aaronluo@cmail.carleton.ca` (SMTP server IP: `189.162.189[.]159`)
to `mark@letsdefend.io`. **Device Action: Blocked** — the gateway stopped the mail.

## 2. Hypothesis

If real: a COVID-themed phishing mail carries a malicious attachment; if the user
opened it, it would install persistence via a scheduled task (rule name hints at
Task Scheduler). To verify: inspect the mail content/attachment, check reputation
of the attachment hash, and confirm whether the mail actually reached the user.

## 3. Investigation & Evidence

**Email Security:** mail body uses urgency ("did you read breaking news about
Covid-19. Open it now!") and contains a **password-protected attachment** with the
password shared in the mail body (`password: infected`) — a classic technique to
prevent the mail gateway from scanning inside the archive.

**Attachment reputation** (hash lookup, file never opened locally):
- MD5 `72c812cf21909a48eb9cceb9e04b865d` / SHA256 `39fb927c32221134a423760c5d1f58bca4cbbcc87c891c79e390a22b63608eb4` (same file: Material.pdf)
- **VirusTotal: 30/61 malicious** — label `trojan.fraud/abdownloader` (downloader)
- **Hybrid Analysis: MALICIOUS, ThreatScore 100/100** — `Trojan.PDF.Fraud`
- VT Code Insights: fake "Purchase Order" lure with intentionally garbled text
  layer to evade OCR/gateway scanners (BEC/phishing pattern)
- Sandbox behavior (VT Behavior tab): drops **100+ files** to disk, makes external
  **HTTP/DNS connections** (10 DNS queries, 31 IPs), and uses anti-analysis
  techniques (`long-sleeps`, `detect-debug-environment`, `checks-network-adapters`)

**Delivery check (Log Management):** Exchange log shows the delivery attempt from
`189.162.189[.]159:49371` to the mail server `172.16.20.3:25` (SMTP). Device
Action was **Blocked → the mail was NOT delivered** to the user's mailbox.

## 4. User Interaction & Scope

None. The mail never reached the user, so the attachment was never opened —
no scheduled task, no C2 traffic, no infection. No other recipients observed
for the same sender/hash.

## 5. Kill Chain / MITRE Mapping

- **Cyber Kill Chain:** stopped at **Delivery** (weaponized PDF never reached the target)
- **MITRE ATT&CK:** T1566.001 (Phishing: Spearphishing Attachment); intended
  follow-up T1053.005 (Scheduled Task) never executed

## 6. Verdict & Rationale

**True Positive.** The threat was real (30/61 VT, ThreatScore 100/100) and the
rule fired correctly. The attack failing (blocked at gateway) does not make the
alert false — TP/FP judges whether the detection was right, not whether the
attacker succeeded.

## 7. Actions Taken / Recommendations

- No containment required — no delivery, no user interaction
- IOCs recorded as case artifacts (hashes, sender address, SMTP IP)
- Recommended: block sender address and SMTP IP at the gateway; keep blocking
  password-protected archives from untrusted senders; user awareness (M1017)
