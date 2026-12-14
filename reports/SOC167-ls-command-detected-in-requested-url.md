# SOC167 - LS Command Detected in Requested URL

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend — Investigation Channel
**Verdict:** ❎ **False Positive** (substring match on the word "skills")

---

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 117 |
| Rule | SOC167 - LS Command Detected in Requested URL |
| Alert Type | Web Attack |
| Severity / Difficulty | High / Easy |
| MITRE ATT&CK | T1190 — Exploit Public-Facing Application |
| Hostname | EliotPRD (client) |
| Source IP | 172.16.17.46 (internal) |
| Destination IP | 188.114.96[.]15 (external — letsdefend.io) |
| Requested URL | `https://letsdefend.io/blog/?s=skills` |
| HTTP Method | GET |
| Device Action | Allowed |
| Trigger Reason | URL Contains LS |

## 2. Requested URL Analysis

The rule name suggests OS command injection, so the first question is whether
`ls` appears in the URL **as a command**. It does not:

- The only occurrence of `ls` is the last two letters of the search term
  **`skills`** (`?s=skills`).
- There is no command separator (`;`, `|`, `&&`, backticks), no shell syntax,
  no encoded payload.
- The request is a plain blog search on a public website.

The trigger reason confirms the cause: the rule matches the bare substring
"LS" anywhere in the URL, without any command context.

## 3. Direction of Traffic

Source 172.16.17.46 is an internal client; destination 188.114.96[.]15 is a
public address → **Company Network → Internet**. This is an employee browsing
an external site, not an inbound attack against company assets.

## 4. Other Traffic From the Same Source

A harmless trigger request does not clear the source device by itself, so all
traffic from 172.16.17.46 was reviewed in Log Management.

| Request | Status | Response Size |
|---|---|---|
| `https://letsdefend.io/blog/` | 200 | 3527 |
| `https://letsdefend.io/blog/red-team-vs-blue-team-learn-the-difference/` | 200 | 6412 |
| `https://letsdefend.io/blog/soc-analyst-career-without-a-degree/` | 200 | 4624 |

Other requests from the same source exist, and all of them are ordinary page
views of the same blog: Firefox user agent, HTTP 200, response sizes that vary
with the page content. No payload evolution, no suspicious destinations.

## 5. Endpoint Check

EliotPRD was reviewed in Endpoint Security. Terminal History contains a single
benign command (`date`). Nothing indicates the host is compromised or being
used to launch attacks.

Note on scope: a command injection would execute on the **destination**
server, not on the requesting client, so this check cannot prove or disprove
injection. It only supports that the source host itself is clean.

## 6. Verdict & Rationale

**False Positive.** The rule fired on the substring "ls" inside the word
"skills". The request is a legitimate blog search from an internal user, and
the rest of the source's traffic is normal browsing.

## 7. Recommendation

Tune the rule so it matches `ls` in command context only — after a command
separator (`;ls`, `|ls`, `&&ls`) or as a standalone token — instead of a plain
substring. As written, it will fire on any URL containing words such as
"skills", "tools" or "details".

## 8. Result & Lessons Learned

Platform result: verdict and traffic classification correct on the first
attempt; one playbook question missed (playbook success 50%). I re-opened the
alert and re-ran the playbook with the corrected answer (100%). Answering
*Yes* opens a follow-up step that asks whether that other traffic is
malicious — it is not, which leads to the same False Positive verdict.

- **The missed question:** "Is There a Different Request/Traffic?" I answered
  *No*, reading it as "is there different **malicious** traffic". The expected
  answer was *Yes* — other requests from the same source did exist (section 4),
  they were simply benign. Playbook questions should be answered literally.
- **A rule's name is not evidence.** "LS Command Detected" was a string match
  with no command behind it. The verdict comes from the URL and the traffic,
  not from the alert title.
- **"This request is harmless" and "this source is harmless" are two separate
  statements.** Before closing as False Positive, review everything the source
  did.
