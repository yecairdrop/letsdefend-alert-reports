# SOC120 - Phishing Mail Detected - Internal to Internal

**Date:** investigated 2026-12-14
**Analyst:** Yakup Efe Çelebi
**Severity:** Medium
**Verdict: FALSE POSITIVE** *(benign internal mail — rule misfire)*

## 1. Alert Summary
Exchange alert: mail flagged as phishing, sent **internally** from `john@letsdefend.io` to
`susie@letsdefend.io`, subject **"Meeting"**. SMTP Address `172.16.20.3` = the company's own
internal mail server. Device Action: Allowed.

## 2. Hypothesis
If real: a compromised internal account spreading phishing laterally. If not: ordinary
employee-to-employee mail that tripped the rule.

## 3. Investigation & Evidence
- **Email Security:** reviewed the mail — ordinary meeting-related content; **no attachment,
  no URL**, no credential request, no urgency/spoofing indicators.
- Sender is a legitimate internal account and the SMTP source is the internal mail server
  (172.16.20.3), consistent with normal internal mail flow.
- Nothing to detonate, no IOC to look up — there is no payload at all.

## 4. Verdict & Rationale
**False Positive.** The detection rule fired on a benign internal mail. A phishing verdict
requires a malicious element (URL/attachment/social engineering); none exists. Key lesson:
**TP/FP judges whether the threat is real** — here there is no threat.

## 5. Actions / Recommendations
- Close as FP; no containment, no mail purge
- Feedback to the SIEM/rule owner: internal-to-internal mails with no URL/attachment
  should be tuned to reduce noise (the union-search FP lesson from SOC Fundamentals)
