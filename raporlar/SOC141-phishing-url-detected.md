# EventID 86 - SOC141 - Phishing URL Detected

**Date:** 2021-03-22 21:23 (alert) / İnceleme: 2026-12-09
**Analyst:** Yakup Efe Çelebi
**Severity:** Low (rule) — inceleme sonrası yükseltildi
**Verdict: TRUE POSITIVE**

## 1. Alert Summary
Proxy-based phishing URL alert. User **ellie** on host **EmilyComp (172.16.17.49)**
requested a suspicious URL delivered via e-mail:

```
hxxp://mogagrocol[.]ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend[.]io
```

Destination: **91.189.114.8:80** (HTTP, unencrypted). Device action: **Allowed**.
User-Agent: Chrome 79 on Windows 7 (outdated OS/browser).

## 2. Hypothesis
If real: a phishing e-mail reached the user, the user clicked the link,
and the machine may have downloaded/executed a payload.

## 3. Investigation & Evidence

**a) Did the user click? — YES**
Log Management (type: Proxy) shows the request at **2021-03-22 21:23:54**,
source 172.16.17.49:55662 → 91.189.114.8:80, action **Allowed**.
A proxy log of the full Request URL means the browser actually made the request
(mail delivery alone would only appear in Exchange logs, not Proxy).

**b) Is the URL malicious? — YES**
- Hybrid Analysis (Falcon Sandbox): **MALICIOUS (100/100)** — URL fetched and
  classified; page serves a file ("MS Windows 95 Internet shortcut" type),
  file hash recorded as artifact.
- VirusTotal: no current detections — treated as supporting evidence only
  (old campaign; absence in feeds does not mean clean).
- URL structure is classic phishing: compromised WordPress site
  (`/wp-content/plugins/akismet/` path abused) + `email=` parameter used to
  validate victim addresses.

**c) Scope — single victim**
Searched domain `mogagrocol` and IP `91.189.114.8` in Log Management:
**only one access from one host** (EmilyComp). No other devices contacted the IOC.

**d) Anomaly noted**
Username is *ellie* but hostname is *EmilyComp* — possible shared machine;
flagged in the case notes.

## 4. Kill Chain / MITRE Mapping
- Cyber Kill Chain: **Delivery → (user click) Exploitation attempt**
- MITRE ATT&CK: **Initial Access → T1566.002 Phishing: Spearphishing Link**

## 5. Verdict & Rationale
**TRUE POSITIVE.** The URL is confirmed malicious (sandbox verdict 100/100,
serves a payload), was delivered by e-mail, and the user **accessed it**
(proxy log, action Allowed). Not a false alarm or benign rule match.

## 6. Actions Taken / Recommendations
- **Containment:** EmilyComp isolated via EDR
- IOCs (URL, domain, IP, file hash) added as case artifacts
- Recommended: delete the phishing mail from all mailboxes, block domain/IP
  at proxy/firewall, reset ellie's credentials, update Windows 7 / Chrome 79
  (M1032 MFA + patching would reduce recurrence)
