# SOC169 - Possible IDOR Attack Detected

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule fired on repeated POST requests from one external address to the same
user-information endpoint of an internal web server. The trigger reason is
consecutive requests to the same page.

## 2. Questions I Set Out to Answer
1. What changes between the requests?
2. Is this one user looking at their own data, or one source walking through
   other users' records?
3. Is this an authorized test, and in which direction does the traffic flow?
4. Did the server hand over the requested records?

## 3. How I Investigated
- **Reading the parameter:** the identifier is in the POST body, so I opened
  the raw log of each request to see which value was sent.
- **Pattern:** listed the requests in order and looked at how the identifier
  changes from one to the next.
- **Response comparison:** put status code and response size side by side for
  each identifier. If access control works, every foreign identifier gets the
  same refusal; if it does not, each one returns different content.
- **Planned test and direction:** mailbox search and address classification.
- **Evidence source:** did not use endpoint command history here, because this
  attack type does not execute anything on the server.

## 4. Lessons Learned
- IDOR has no payload. Every individual request looks legitimate; the
  detection is behavioral: one source, one endpoint, many identifiers.
- Response size is the test for success in this attack type.
- The HTTP method depends on how the application is built, not on the attack
  type. Both the URL and the POST parameters have to be read every time.
- The right evidence source depends on the attack type. What settles a
  command injection case tells you nothing here.
