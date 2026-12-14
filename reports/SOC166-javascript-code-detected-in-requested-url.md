# SOC166 - Javascript Code Detected in Requested URL

**Analyst:** Yakup Efe Çelebi
**Platform:** LetsDefend — Investigation Channel
**Verdict:** ✅ **True Positive** (attack unsuccessful — no reflection, no victim traffic)

---

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 116 |
| Event Time | 2022-02-26 18:56:46 +03:00 |
| Rule | SOC166 - Javascript Code Detected in Requested URL |
| Alert Type | Web Attack |
| Severity / Difficulty | Medium / Easy |
| MITRE ATT&CK | T1190 — Exploit Public-Facing Application |
| Hostname | WebServer1002 |
| Destination IP | 172.16.17.17 (internal web server) |
| Source IP | 112.85.42[.]13 (external) |
| Requested URL | `https://172.16.17.17/search/?q=<script>javascript:alert(1)</script>` |
| HTTP Method | GET |
| Device Action | **Allowed** — request reached the server, outcome must be verified |
| Trigger Reason | Javascript code detected in URL |

## 2. Payload Analysis

The `q=` parameter of the `/search/` endpoint carries user-controlled input that
the application may echo back into the results page — the classic **reflected
XSS** injection point. The attacker sent several payload variants:

| Payload (decoded) | Technique |
|---|---|
| `q=test` | Benign probe — checks whether input is reflected. Baseline response: **200, 885 bytes** |
| `<script>javascript:alert(1)</script>` | Plain script-tag injection, PoC popup |
| `<img src=q onerror=prompt(8)>` | Event-handler XSS — broken image triggers `onerror`, bypasses `<script>` filters |
| `<svg><script>alert(1)` | SVG-context injection, another common filter bypass |
| `<script>for((i)in(self))eval(i)(1)</script>` | Obfuscated execution via `eval` loop — evades signature matching on `alert(` |

All payloads are **proof-of-concept** (`alert`/`prompt`): the attacker was
testing whether arbitrary JavaScript executes before escalating to a real
payload (cookie theft, redirect). Several payloads also contained junk `$`
characters — a filter-evasion attempt.

## 3. Planned Test Check

Searched the corporate mailbox for any content referencing the source IP,
the target hostname, or a scheduled web-application test covering this date.
No matching penetration-test announcement was found → **Not planned**.

## 4. Direction of Traffic

Source 112.85.42[.]13 is a public internet address; destination 172.16.17.17
is an internal web server → **Internet → Company Network**.

## 5. Was the Attack Successful?

XSS succeeds in the **victim's browser**, not on the server — so server-side
command history is irrelevant here. Two checks decide the outcome:

**a) Was the payload reflected?** — No.

| Request | Status | Response Size |
|---|---|---|
| `q=test` (benign baseline) | 200 | 885 bytes |
| Every XSS payload request | **302 (redirect)** | **0 bytes** |

Payload requests were answered with an empty-body redirect instead of the
search results page. The input was never echoed back, so there was no page
carrying the script for any browser to execute — the kill chain breaks at the
reflection step.

**b) Did any victim contact the attacker?** — No.

Searched Log Management for traffic with **destination = 112.85.42[.]13**.
No requests from any internal host toward the attacker's address were found —
no browser ever executed the injected code.

→ Attack **unsuccessful**.

## 6. Verdict & Rationale

**True Positive.** The rule fired on genuine reflected-XSS attempts from an
external address — real malicious traffic, correctly detected. The attempts
failed (no reflection, no victim contact), which lowers the required response,
not the verdict.

## 7. Actions Taken / Recommended

- Alert closed as **True Positive**; no Tier 2 escalation required (no
  successful execution, no victim impact).
- Recommend blocking 112.85.42[.]13 at the perimeter firewall — the source
  shows persistent, iterating attack behavior.
- Recommend reviewing `/search/` input handling: the current redirect behavior
  worked, but output encoding / CSP should be verified as defense in depth.

## 8. Lessons Learned

- **Status codes are read against the attacker's goal.** For reflected XSS the
  attacker wants a 200 page that echoes his input; a 302 with a 0-byte body
  means no reflection ever happened.
- **"Allowed/Permitted" means the device didn't block — not that the attack
  worked.** It only tells the analyst that the outcome must be investigated.
- **XSS success evidence lives on the victim side.** Server logs can't show
  JavaScript executing in a browser; the tell is traffic from internal hosts
  to the attacker's infrastructure.
- `alert()` / `prompt()` payloads mark the reconnaissance phase — the attacker
  confirms execution before deploying a real payload.
