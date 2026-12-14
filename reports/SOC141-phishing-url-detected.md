# SOC141 - Phishing URL Detected

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend SOC simulation
**Category:** Phishing / Proxy · **MITRE:** T1566.002 (Spearphishing Link)
**Status:** Investigated and closed (playbook completed)

> This writeup documents how the alert was investigated, not the answer key.
> The verdict, playbook answers and exact findings are left out on purpose so
> the exercise stays an exercise.

## 1. What the Alert Showed
A proxy-based rule flagged an internal user's request to a URL that had been
delivered by e-mail. The alert provides the user, the host, the requested URL,
the destination address and the proxy's device action.

## 2. Questions I Set Out to Answer
1. Did the user only receive the link, or did the browser actually request it?
2. Is the URL malicious?
3. Did any other host in the network contact the same destination?
4. If the link was opened, does the host need to be contained?

## 3. How I Investigated
- **Click or no click:** searched Log Management for the source host and
  filtered on proxy logs. A proxy record of the full URL means the browser made
  the request; mail delivery alone would only appear in mail logs.
- **URL reputation:** submitted the URL to a sandbox (Hybrid Analysis) and to
  VirusTotal, and read the URL structure itself (path, parameters) for
  phishing patterns. The URL was never opened on my own machine.
- **Scope:** searched the domain and the destination IP across all logs to see
  whether other devices reached the same indicator.
- **Endpoint:** reviewed the host in Endpoint Security and decided on
  containment based on the evidence above.
- **Documentation:** recorded the indicators as case artifacts.

## 4. Lessons Learned
- A proxy log and a mail log answer different questions: "was it delivered"
  versus "was it visited".
- An empty VirusTotal result is not proof of a clean URL, especially for old
  campaigns. A sandbox run is stronger evidence than a reputation lookup.
- Scoping (who else touched this indicator) is part of every investigation,
  not an optional extra.
- Small inconsistencies in the alert, such as a username that does not match
  the hostname, are worth noting in the case even if they do not change the
  outcome.
