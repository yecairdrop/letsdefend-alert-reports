# SOC114 - Malicious Attachment Detected - Phishing Alert

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Phishing / Exchange · **MITRE:** T1598.001
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A mail gateway rule flagged an invoice-themed e-mail with an attachment, sent
from an external address to an internal user. The alert provides sender,
recipient, SMTP source address, subject and the gateway's device action.

## 2. Questions I Set Out to Answer
1. Is the attachment malicious?
2. Was the mail delivered to the mailbox?
3. Did the user open the attachment?
4. If so, what did it do on the host and on the network?
5. Which response actions follow from that?

## 3. How I Investigated
- **Attachment reputation:** hash lookup on VirusTotal and Hybrid Analysis.
  The file was never opened locally.
- **Delivery:** device action in the alert, confirmed against the Exchange
  record in Log Management.
- **Execution:** built a single timeline from three independent sources and
  checked whether their timestamps support each other:
  - Endpoint Security process list on the recipient's host (what started, in
    what order, with which parent process)
  - Proxy logs for outbound connections from that host
  - The mail record itself
- **Scope:** looked for the same indicators on other hosts.
- **Response:** chose containment and follow-up actions based on what the
  timeline showed.

## 4. Lessons Learned
- One source is a hint; two or three sources that agree on the same minutes
  are evidence. Correlating mail, network and endpoint telemetry is what turns
  suspicion into a finding.
- The process tree matters more than any single process name: what launched
  what, and how soon after the mail was opened.
- If credential-harvesting tooling may have run on a host, isolating the host
  is not enough. The user's credentials have to be treated as exposed.
