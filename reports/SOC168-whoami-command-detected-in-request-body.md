# SOC168 - Whoami Command Detected in Request Body

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule fired on a POST request to an internal web server because the request
body contained the string `whoami`. The requested URL itself looks harmless.
The alert provides the source and destination addresses and the URL.

## 2. Questions I Set Out to Answer
1. What is in the request body, and is the matched string a command or part
   of something else?
2. What else did the same source send, and in what order?
3. Is this an authorized test, and in which direction does the traffic flow?
4. Did the commands run on the server?
5. If they did, what did the attacker get access to?

## 3. How I Investigated
- **Reading the body:** the URL column shows nothing useful for a POST, so I
  opened the raw log of each request and read the POST parameters.
- **Sequence:** listed all requests from the source in time order with their
  parameters, status codes and response sizes, and compared the sizes with
  each other.
- **Destination host:** because the target is an internal server, opened it in
  Endpoint Security and compared its terminal history with the requests seen
  in the web logs: same commands, same order, same time window?
- **Separating noise:** set aside older entries in the terminal history that
  belong to routine administration.
- **Planned test and direction:** mailbox search and address classification.
- **Response:** decided on escalation and recommendations from what the two
  sources showed together.

## 4. Lessons Learned
- A POST payload is not in the URL. Without opening the raw log, the request
  looks like an ordinary page visit.
- Command history is checked on the destination host, and only makes sense
  when that host belongs to us.
- Response size is a hint; command history is the proof.
- The seriousness of an incident comes from what was accessed, not from the
  string the rule happened to match on.
