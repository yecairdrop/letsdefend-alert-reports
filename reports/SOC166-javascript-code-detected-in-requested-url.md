# SOC166 - Javascript Code Detected in Requested URL

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule fired on a GET request to a search endpoint of an internal web server,
because the query parameter contained a script tag. The alert provides the
source and destination addresses, the requested URL and the device action.

## 2. Questions I Set Out to Answer
1. What does each payload do, and how do the attempts develop over time?
2. Is this an authorized test, and in which direction does the traffic flow?
3. Was the injected input reflected back in a page?
4. Did any browser inside the network execute it?

## 3. How I Investigated
- **Baseline first:** found an ordinary, harmless request to the same endpoint
  and noted its status code and response size as the reference.
- **Payload analysis:** read every request from the source in order and
  described the technique behind each variant: plain script tag, event-handler
  injection through a broken image, SVG context, obfuscated execution, and
  junk characters added to confuse filters.
- **Reflection check:** compared the status code and response size of the
  payload requests with the baseline.
- **Victim-side check:** searched Log Management with the attacker's address
  as *destination*, looking for requests from internal hosts toward it.
- **Planned test and direction:** mailbox search and address classification,
  as in the other web alerts.

## 4. Lessons Learned
- XSS runs in the victim's browser, not on the server. Server command history
  is irrelevant, and the web server's response alone cannot settle the
  question. The deciding evidence is traffic from internal hosts toward the
  attacker.
- A status code has to be read against what the attacker wanted. For reflected
  XSS the goal is a page that echoes the input back.
- "Allowed" means the security device did not block the request. It says
  nothing about whether the attack worked; it only means the outcome has to
  be investigated.
- `alert()` and `prompt()` payloads are proof-of-concept tests that come
  before a real payload.
