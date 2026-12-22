# SOC282 - Phishing Alert - Deceptive Mail Detected

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Phishing / Exchange · **MITRE:** T1566, T1566.002, T1059, T1204
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A mail gateway rule flagged a promotional e-mail sent from an external address
to an internal user. The alert provides sender, recipient, SMTP source address,
subject and the gateway's device action. The mail carries both a link and an
attachment.

## 2. Questions I Set Out to Answer
1. Is the mail deceptive, and is what it delivers malicious?
2. Did it reach the mailbox?
3. Did the user click, and if so, did anything get downloaded?
4. Was the downloaded file only saved, or also executed?
5. If commands ran on the host, did the user type them or did a program?

## 3. How I Investigated
- **Mail review:** sender domain compared with the brand it claims to be,
  wording checked for the usual pressure pattern (reward plus urgency), link
  and attachment noted separately because each needs its own check.
- **Link reputation:** looked up through threat intelligence. In a real
  environment the address would be copied and submitted to a scanner rather
  than opened from an analyst workstation.
- **Delivery:** device action in the alert.
- **Click:** browser history on the recipient's host, read against the time
  the mailbox was opened.
- **Execution:** process list on the same host. I looked for a process that
  started shortly after the download and read its parent, its path and its
  command line.
- **File identity:** took the image hash from the endpoint record instead of
  downloading the sample, then looked the hash up on VirusTotal. The file name
  was ignored as an identifier.
- **User or program:** terminal history showed a burst of system and network
  enumeration commands. Before attributing them I checked three things:
  - spacing between commands (human pace or scripted pace)
  - how the shell was invoked (interactive window or one-shot call)
  - which process was the parent of the shell
- **Timeline:** mail arrival, mailbox access, download, first process start
  and first command placed on one line, each with the source it came from.
- **Response:** worked through the playbook in order (parse the mail, check
  for links and attachments, analyse them, confirm delivery, confirm whether
  the user opened it) and chose the mailbox and host actions from what the
  timeline showed.

## 4. Limits of What I Confirmed
- My verdict rested mainly on endpoint evidence. On the first pass I closed
  the alert before finishing the playbook, then reopened it and completed
  every step.
- Outbound connections from the host should be confirmed in network logs
  independently of the reputation report: a report says where a sample usually
  connects, the logs say where this host actually connected.
- Reputation tags on the sample indicated sandbox-evasion behaviour, so a
  clean sandbox run would not have been evidence of a harmless file.

## 5. Lessons Learned
- A file name is a label, a hash is an identity. The same sample appears under
  different names on different hosts.
- A process name alone says little. Built-in system tools are used by
  administrators and attackers alike; the parent process is what separates the
  two.
- Tempo, invocation style and command choice are indicators. The parent-child
  chain is the evidence.
- Downloaded, executed and issuing commands are three separate claims, each
  proven in a different place.
- Alert time and incident time are not the same thing. A mail can sit in a
  mailbox for hours before the click.
- The alert type tells you where to start: a mail-server alert starts in the
  mail record, not in the web logs.
