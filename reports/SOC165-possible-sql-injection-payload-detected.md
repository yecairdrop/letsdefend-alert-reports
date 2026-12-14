# SOC165 - Possible SQL Injection Payload Detected

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule fired on a GET request to a search endpoint of an internal web server,
because the URL contained an always-true SQL condition in URL-encoded form.
The alert provides the source and destination addresses, the requested URL and
the device action.

## 2. Questions I Set Out to Answer
1. What does the payload say once it is decoded, and what is it trying to do?
2. What else did the same source send?
3. Is this an authorized test?
4. In which direction does the traffic flow?
5. Did any of the requests succeed?

## 3. How I Investigated
- **Payload decoding:** URL-decoded each request by hand (`%22`, `%27`, `%20`,
  `%3D`) and put the results in a table with the technique each one
  represents: quote-context testing, always-true conditions, column counting
  with `ORDER BY`.
- **Log review:** searched Log Management for the source address and read the
  raw log of every request in order, noting status code and response size.
- **Planned test:** searched the mailbox for announcements mentioning the
  addresses or a penetration test, then compared any hit against the alert on
  three points: target host, source and date.
- **Success, from the web side:** compared the response sizes and status codes
  of the injection attempts with each other and with a normal request.
- **Success, from the host side:** checked the web server's terminal history
  in Endpoint Security for commands around the time of the attack, since SQL
  injection can lead to command execution.

## 4. Lessons Learned
- Web attacks are investigated in the web logs first. Endpoint data comes in
  later, to confirm or rule out what happened after the request.
- Response size is the main tool for judging an injection: leaked data changes
  the size, an error page does not.
- Finding a penetration-test e-mail is not enough. Its scope has to match the
  alert's host, source and date.
- Planned-test announcements are found by searching mail content, not by
  filtering on the attacker's address as sender.
