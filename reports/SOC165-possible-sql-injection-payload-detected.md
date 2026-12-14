# SOC165 - Possible SQL Injection Payload Detected

**Analyst:** Yakup Efe Çelebi
**Severity:** High · **Type:** Web Attack · **MITRE:** T1190 (Exploit Public-Facing Application)
**Verdict: TRUE POSITIVE** *(real SQL injection attempt — unsuccessful, no escalation; block source IP)*

## 1. Alert Summary
WAF/SIEM rule fired on a request to the public web server **WebServer1001** (172.16.17.18):
`GET /search/?q=%22%20OR%201%20%3D%201%20--%20-` from external IP `167.99.169[.]17`.
Trigger reason: "Requested URL Contains OR 1 = 1". **Device Action: Allowed** — the request
reached the server. User-Agent is a plain Firefox string (spoofable, proves nothing).

## 2. Payload Analysis
URL-decoding the requests from the attacker IP in the access logs:

| Encoded | Decoded | Technique |
|---|---|---|
| `%22%20OR%201%20%3D%201%20--%20-` | `" OR 1 = 1 -- -` | Always-true condition (double-quote context) |
| `1%27%20ORDER%20BY%203--%2B` | `1' ORDER BY 3-- +` | **Column-count enumeration** — preparation for a UNION-based injection |
| `%27%20OR%20%27x%27%3D%27x` | `' OR 'x'='x` | Always-true condition (single-quote context) |

This is a systematic probe: testing quote context first, then mapping column count for
UNION SELECT — standard SQLi methodology, not random noise.

## 3. Was It a Planned Test?
Mailbox search surfaced a "Planned Scanning" announcement — but scope-checking eliminated it:
it covers host **PentestMachine (172.16.20.5)** on **13.06.2021**, while our traffic comes from
an **external** IP in **February 2022**. Wrong host, wrong source, wrong date → **not a planned
test**. (Lesson: finding a pentest mail is not enough — the scope must match.)

## 4. Was the Attack Successful?
Two independent sources say no:
- **Access logs:** every injection attempt returned **HTTP 500 with a constant 948-byte
  response** — the same error page each time. A successful injection leaks data, which
  shows up as larger / varying response sizes. No variation = nothing returned.
- **Endpoint (terminal history):** no command execution around the attack window — only
  routine admin deployment (docker-compose) three weeks earlier. No `xp_cmdshell`-style
  post-exploitation.

Traffic direction: Internet → Company Network (external attacker against internal web server).

## 5. Verdict & Rationale
**True Positive.** The rule caught a genuine SQL injection attack. The attempts failing does
not change the verdict — it changes the response: no Tier 2 escalation, no containment needed.

## 6. Actions / Recommendations
- Block `167.99.169[.]17` at the perimeter firewall
- Review input validation / parameterized queries on the `/search` endpoint
- Keep monitoring the endpoint for retries from new source IPs
