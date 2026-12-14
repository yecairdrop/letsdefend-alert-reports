# SOC120 - Phishing Mail Detected - Internal to Internal

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Phishing / Exchange
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A phishing rule fired on an e-mail sent from one internal mailbox to another.
The alert provides sender, recipient, subject and the SMTP source address.

## 2. Questions I Set Out to Answer
1. Is this a compromised internal account spreading phishing to colleagues,
   or ordinary employee-to-employee mail?
2. Does the mail carry anything that could harm the recipient: a link, an
   attachment, a request for credentials?
3. Is the sending path consistent with normal internal mail flow?

## 3. How I Investigated
- **Mail content:** opened the message in Email Security and checked for
  attachments, URLs, urgency, impersonation and credential requests.
- **Sending path:** compared the SMTP source address in the alert with the
  company's own mail server to see whether the mail travelled the normal
  internal route.
- **Indicators:** listed what could be looked up or detonated (hashes, URLs,
  domains) and proceeded according to what was actually present.

## 4. Lessons Learned
- A phishing verdict needs a malicious element. The rule firing is only the
  reason to look, not the conclusion.
- Internal-to-internal alerts have two very different explanations, and the
  mail content is what separates them.
- Closing an alert is also a chance to give feedback on the rule that raised
  it, so the same noise does not come back.
