# SOC170 - Passwd Found in Requested URL - Possible LFI Attack

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend — Investigation Channel
**Verdict:** ✅ **True Positive** (attack unsuccessful — server error, empty response)

---

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 120 |
| Event Time | 2022-03-01 10:10:41 +03:00 |
| Rule | SOC170 - Passwd Found in Requested URL - Possible LFI Attack |
| Alert Type | Web Attack |
| Severity / Difficulty | High / Easy |
| MITRE ATT&CK | T1190 — Exploit Public-Facing Application |
| Hostname | WebServer1006 |
| Destination IP | 172.16.17.13 (internal web server) |
| Source IP | 106.55.45[.]162 (external) |
| Requested URL | `https://172.16.17.13/?file=../../../../etc/passwd` |
| HTTP Method | GET |
| Device Action | Allowed |
| Trigger Reason | URL Contains passwd |

## 2. Payload Analysis

```
/?file=../../../../etc/passwd
```

- The `file` parameter tells the application which file to load.
- `../` moves one directory up; four of them climb out of the web root toward
  the filesystem root.
- `/etc/passwd` is the Linux file listing local user accounts — the standard
  first target when testing for file inclusion.

This is a **Local File Inclusion** attempt using directory traversal. The
parameter value is a local path, not an `http://` address, so it is LFI rather
than RFI.

The rule matches the bare string "passwd", so the context had to be checked
(compare SOC167, where "ls" was only part of the word "skills"). Here the
string is part of a real traversal path — the trigger is genuine.

## 3. Log Analysis

Log Management shows a **single request** from 106.55.45[.]162:

| Request | Status | Response Size |
|---|---|---|
| `GET /?file=../../../../etc/passwd` | **500** | **0** |

There is no follow-up: no encoded variants, no other target files. The source
tried once and stopped.

## 4. Planned Test Check

No planned-test notification matching this source, target and date was
identified → **Not planned**.

## 5. Direction of Traffic

External source → internal web server: **Internet → Company Network**.

## 6. Was the Attack Successful?

No.

- **HTTP 500** — the server failed while handling the request instead of
  serving a file.
- **Response size 0** — nothing was returned. A successful read of
  `/etc/passwd` would produce a 200 response carrying the file's contents.

File inclusion reads a file rather than running a command, so endpoint command
history is not the relevant evidence here; the web response is.

## 7. Verdict & Rationale

**True Positive.** A genuine LFI attempt from an external address, correctly
detected. It failed, which affects the response actions, not the verdict.

## 8. Actions Taken / Recommended

- Alert closed as **True Positive**; no Tier 2 escalation required (no data
  returned).
- Recommended: block 106.55.45[.]162 at the perimeter.
- Recommended: review how the `file` parameter is handled. The request ended
  in a server error rather than a clean rejection, which suggests the input
  reached the file-loading code. An allow-list of permitted files would be
  safer.

## 9. Lessons Learned

- **LFI vs RFI is decided by the parameter value:** a local path with `../`
  is LFI, an external `http://` address is RFI.
- **Same string, different verdicts.** A substring rule fired in both SOC167
  ("ls" in "skills" → False Positive) and here ("passwd" in a traversal path
  → True Positive). The rule's match is only the starting point.
- **A 500 is a failed attack but not a clean bill of health.** It shows the
  attacker's input broke something in the application, which is worth
  reporting to the application owner.
