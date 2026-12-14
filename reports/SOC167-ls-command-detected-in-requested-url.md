# SOC167 - LS Command Detected in Requested URL

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule named after OS command injection fired on a GET request. The trigger
reason states that the URL contains the string "LS". The alert provides the
source host, source and destination addresses and the requested URL.

## 2. Questions I Set Out to Answer
1. Where exactly does the matched string appear in the URL, and in what
   context?
2. Which side is internal and which is external, so in which direction does
   the traffic flow?
3. What else did the same source do?
4. Does the source host itself show anything unusual?

## 3. How I Investigated
- **Context of the match:** read the requested URL before opening any log and
  checked whether the matched string stands as a command (after a separator
  such as `;`, `|` or `&&`, or as a standalone token) or is simply part of
  something else.
- **Direction:** classified source and destination as internal or external.
- **Other traffic:** reviewed every request from the source in Log Management:
  destinations, status codes, response sizes and whether the sequence looks
  like an attacker iterating on payloads or like a person browsing.
- **Endpoint:** reviewed the source host's terminal history in Endpoint
  Security.
- **Rule feedback:** wrote a tuning recommendation for the rule based on how
  it matches.

## 4. Lessons Learned
- A rule's name is not evidence. The verdict comes from the URL and the
  traffic, not from the alert title.
- "This request is harmless" and "this source is harmless" are two separate
  statements. Both have to be checked before an alert is closed.
- Command injection executes on the host that *receives* the request. Checking
  the sender's terminal history shows whether that machine is healthy, but it
  cannot prove or disprove an injection on the destination.
- Read each playbook step literally. I misread one step on the first run and
  had to repeat it: whether other traffic exists and whether that traffic is
  malicious are two different questions.
