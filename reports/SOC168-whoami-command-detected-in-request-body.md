# SOC168 - Whoami Command Detected in Request Body

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend — Investigation Channel
**Verdict:** ✅ **True Positive** (attack successful — commands executed, password hashes exposed)

---

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 118 |
| Event Time | 2022-02-28 04:12:45 +03:00 |
| Rule | SOC168 - Whoami Command Detected in Request Body |
| Alert Type | Web Attack |
| Severity / Difficulty | High / Easy |
| MITRE ATT&CK | T1190 — Exploit Public-Facing Application |
| Hostname | WebServer1004 |
| Destination IP | 172.16.17.16 (internal web server) |
| Source IP | 61.177.172[.]87 (external) |
| Requested URL | `https://172.16.17.16/video/` |
| HTTP Method | **POST** |
| Device Action | Allowed |
| Trigger Reason | Request Body Contains whoami string |

## 2. Payload Analysis

The requested URL looks harmless (`/video/`). The payload travels in the
**POST body**, so it is only visible in the raw log, not in the URL column:

```
POST /video/
POST Parameters: ?c=whoami
```

Unlike SOC167, `whoami` here is not part of another word — it is the complete
value of the `c` parameter. There is not even a command separator: whatever is
sent in `c` appears to be passed straight to the operating system.

## 3. Log Analysis

All requests from 61.177.172[.]87 to the web server were reviewed in Log
Management. Every request is a POST to `/video/` carrying a different OS
command in the `c` parameter.

| POST parameter | Status | Response Size |
|---|---|---|
| `?c=ls` | 200 | 1021 |
| `?c=whoami` | 200 | 912 |

All requests returned HTTP 200, and the response size **changes with the
command** — consistent with command output being returned in the page. (In the
failed SQL injection of SOC165 every response was an identical 500 / 948
bytes.)

## 4. Planned Test Check

The source is a public internet address and no planned-test notification
matching this source, target and date was identified → **Not planned**.

## 5. Direction of Traffic

External source → internal web server: **Internet → Company Network**.

## 6. Was the Attack Successful?

Command injection executes on the **destination** server, and this time the
destination is ours, so its command history is the deciding evidence.

Endpoint Security → WebServer1004 → Terminal History:

| Time (28.02.2022) | Command | What the attacker gained |
|---|---|---|
| 04:11 | `ls` | Confirms execution, lists the directory |
| 04:12 | `whoami` | Identity of the web application user |
| 04:13 | `uname` | Operating system information |
| 04:14 | `cat /etc/passwd` | All local user accounts |
| 04:17 | `cat /etc/shadow` | **Password hashes** |

(Two older `docker-compose` entries from 08.02.2022 are deployment activity
and unrelated.)

The commands seen in the web logs were executed on the server, in the same
order and in the same time window as the alert. Two independent sources agree
→ **attack successful**.

Reading `/etc/shadow` normally requires root, which strongly suggests the web
application runs with root privileges. The hashes must be treated as
compromised: they can be cracked offline and reused to log in directly.

The roughly one-minute, uneven spacing between commands points to a manual,
hands-on-keyboard attacker rather than an automated scanner.

## 7. Verdict & Rationale

**True Positive.** A real command injection attack from an external address,
confirmed as successful by both web logs (HTTP 200, varying response sizes)
and endpoint command history.

## 8. Actions Taken / Recommended

- Alert closed as **True Positive** and **escalated to Tier 2** — the server
  executed attacker-supplied commands and credential material was exposed.
- Recommended: isolate WebServer1004 until it is reviewed for persistence
  (web shells, new accounts, scheduled jobs).
- Recommended: reset every credential stored on the server.
- Recommended: block 61.177.172[.]87 at the perimeter.
- Recommended: fix the `/video/` endpoint so user input never reaches a shell,
  and run the web application under a non-root account.

## 9. Lessons Learned

- **A POST payload is not in the URL.** The URL column showed only `/video/`;
  the command was visible only after opening the raw log.
- **Check command history on the destination host.** In SOC167 the destination
  was an external site, so there was nothing to check. Here the target was an
  internal server and its terminal history settled the case.
- **Response size is a hint, command history is the proof.** Varying sizes
  suggested success; the executed commands confirmed it.
- **The severity comes from what was read, not from the rule name.** The alert
  fired on `whoami`; the real damage was `/etc/shadow` five minutes later.
