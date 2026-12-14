# SOC170 - Passwd Found in Requested URL - Possible LFI Attack

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A rule fired on a GET request to an internal web server because the URL
contained the string "passwd" in a file parameter. The alert provides the
source and destination addresses and the requested URL.

## 2. Questions I Set Out to Answer
1. Is the matched string part of a real file path, or part of something
   harmless?
2. Is the parameter pointing at a local file or at a remote address?
3. How many requests did the source send, and did it try variations?
4. Did the server return the file?

## 3. How I Investigated
- **Context of the match:** read the parameter value piece by piece: what the
  parameter is for, what each `../` does, and which file the path ends at.
  After an earlier alert where a substring rule matched inside an ordinary
  word, this check comes first.
- **Local or remote:** a local path with directory traversal and an external
  `http://` address are two different attack types, so the parameter value
  decides which one this is.
- **Log review:** searched Log Management for the source and counted its
  requests, looking for encoded variants or other target files.
- **Response check:** read the status code and response size and compared them
  with what a returned file would look like.
- **Planned test and direction:** mailbox search and address classification.

## 4. Lessons Learned
- The same kind of substring rule can fire on a real attack and on an innocent
  word. The match is only the starting point.
- For file inclusion the evidence is in the web response. Nothing is executed,
  so command history is not the place to look.
- A server error in response to attacker input is worth reporting to the
  application owner even when nothing was disclosed, because it shows the
  input reached code that could not handle it.
