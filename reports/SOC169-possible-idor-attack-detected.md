# SOC169 - Possible IDOR Attack Detected

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend — Investigation Channel
**Verdict:** ✅ **True Positive** (attack successful — other users' data returned)

---

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 119 |
| Event Time | 2022-02-28 22:48:05 +03:00 |
| Rule | SOC169 - Possible IDOR Attack Detected |
| Alert Type | Web Attack |
| Severity / Difficulty | Medium / Medium |
| MITRE ATT&CK | T1190 — Exploit Public-Facing Application |
| Hostname | WebServer1005 |
| Destination IP | 172.16.17.15 (internal web server) |
| Source IP | 134.209.118[.]137 (external) |
| Requested URL | `https://172.16.17.15/get_user_info/` |
| HTTP Method | POST |
| Device Action | Allowed |
| Trigger Reason | consecutive requests to the same page |

## 2. What Makes This Request Suspicious

IDOR (Insecure Direct Object Reference) has no payload. Nothing in the request
looks malicious — no quotes, no tags, no shell characters:

```
POST /get_user_info/
POST Parameters: ?user_id=1
```

A single request like this is normal application use. What makes it an attack
is the **pattern**: the same source asks the same endpoint for one user ID
after another. A legitimate user only ever needs their own.

## 3. Log Analysis

All requests from 134.209.118[.]137 were reviewed in Log Management (raw logs,
since the parameter is in the POST body and not in the URL).

- Every request is a POST to `/get_user_info/`.
- The `user_id` value changes from request to request — IDs 1 through 4 were
  requested one by one.
- Every request returned **HTTP 200**.
- The **response size differs per ID** (for example `user_id=1` → 188 bytes).

## 4. Planned Test Check

No planned-test notification matching this source, target and date was
identified → **Not planned**.

## 5. Direction of Traffic

External source → internal web server: **Internet → Company Network**.

## 6. Was the Attack Successful?

For IDOR the evidence is the response, not the endpoint — no command runs on
the server, so command history has nothing to show.

- If access control worked, every foreign ID would get the same answer: an
  error page of constant size, a 403, or a redirect.
- Here each ID returned **200 with a different size**. Different sizes mean
  different content — a separate user record for each ID.

→ The application returned other users' information to an external
source that had no reason to see them. **Attack successful.**

## 7. Verdict & Rationale

**True Positive.** An external address enumerated user IDs on
`/get_user_info/` and received a distinct, successful response for each one.
User data was disclosed.

## 8. Actions Taken / Recommended

- Alert closed as **True Positive** and **escalated to Tier 2** — personal
  data of multiple users was exposed.
- Recommended: block 134.209.118[.]137 at the perimeter.
- Recommended: identify exactly which user records were returned, for impact
  assessment and any notification duty.
- Recommended: fix `/get_user_info/` so the server checks that the requested
  `user_id` belongs to the authenticated session.

## 9. Lessons Learned

- **IDOR hides in normal-looking traffic.** There is no signature to match;
  the detection is behavioral — one source, one endpoint, many IDs.
- **Response size is the success test.** Same size for every ID means access
  was denied; a different size per ID means real records came back.
- **The HTTP method depends on the application, not on the attack type.**
  The ID was in the POST body here, so the URL column alone showed nothing.
- **Pick the evidence source by attack type.** Command history decided the
  command injection case (SOC168); here it is irrelevant and the web log
  decides.
