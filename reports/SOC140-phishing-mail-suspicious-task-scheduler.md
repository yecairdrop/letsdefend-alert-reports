# SOC140 - Phishing Mail Detected - Suspicious Task Scheduler

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Phishing / Exchange · **MITRE:** T1566.001 (Spearphishing Attachment), T1053.005 (Scheduled Task)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A mail gateway rule flagged an inbound e-mail with a pandemic-themed subject
sent from an external address to an internal user. The alert provides sender,
recipient, SMTP source address, subject and the gateway's device action.

## 2. Questions I Set Out to Answer
1. What does the mail contain: a link, an attachment, both?
2. Is the content malicious?
3. Did the mail actually reach the user's mailbox?
4. If it did, was the attachment opened, and what happened on the host?

## 3. How I Investigated
- **Mail content:** opened the message in Email Security and read the body for
  social-engineering cues (urgency, topical lure) and for how the attachment
  was packaged.
- **Attachment reputation:** looked up the attachment by hash on VirusTotal
  and Hybrid Analysis instead of opening it, and read the sandbox behavior
  report (dropped files, network activity, anti-analysis techniques).
- **Delivery:** checked the Exchange record in Log Management and compared it
  with the device action in the alert to establish whether the mail was
  delivered.
- **User interaction and scope:** checked for other recipients of the same
  sender or hash and for any follow-up activity on the recipient's host.
- **Mapping:** placed the activity on the Cyber Kill Chain to state how far
  the attack progressed.

## 4. Lessons Learned
- A password-protected archive with the password written in the mail body is a
  technique for getting past gateway scanning, and is a warning sign in itself.
- Whether a detection is correct and whether the attack succeeded are two
  separate questions. The first decides true or false positive; the second
  decides which response actions are needed.
- The device action in the alert tells you where to look next: a blocked mail
  and a delivered mail lead to very different investigations.
