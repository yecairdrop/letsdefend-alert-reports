# Challenge: Phishing Email (German PayPal Lure)

**Analyst:** Yakup Efe Çelebi
**Type:** Email header & URL analysis (LetsDefend DFIR challenge, solved 5/5)
**Verdict: PHISHING** — spoofed PayPal mail abusing a trusted cloud storage service to host the phishing page

> This writeup documents the method, not the answer key. Exact answer values
> (addresses, domains, URLs) are left out on purpose so the challenge stays a
> challenge.

## 1. Scenario
The victim's address was leaked and received a German-language mail posing as PayPal,
asking the user to click a link to "activate delivery". The `.eml` file was analyzed in
an isolated VM using Thunderbird's message source view. No link was opened on the host.

## 2. Header Analysis
Each header was read for what it can and cannot prove:

- **From** displayed a PayPal-style sender — attacker-controlled text, worth nothing on
  its own.
- **Return-Path** pointed to a randomly generated subdomain with no relation to PayPal.
  A From / Return-Path mismatch is the first spoofing indicator.
- **Received** showed the mail physically originating from an unrelated third-party
  website's server (likely compromised), not from PayPal infrastructure. Second indicator.
- **Received-SPF: pass** — and this is the trap. The header also names the sending IP
  ("designates … as permitted sender"), which is where the sender address comes from.

Key lesson: **SPF pass does not mean the mail is clean.** SPF validates the envelope
(Return-Path) domain — the attacker's own domain, whose SPF record they control. Checking
that the From domain aligns is DMARC's job, and PayPal's domain appears nowhere in this
chain.

## 3. URL Analysis
The link in the body was extracted from the HTML source (`href`), not from the visible
text, and checked on VirusTotal in two ways:

| Lookup | Result | Meaning |
|---|---|---|
| The **domain** only | Clean — a long-established, top-ranked cloud provider domain | The domain itself is legitimate |
| The **full URL** including the path | Flagged as phishing / malicious by several vendors | The hosted file is the threat |

This is **legitimate service abuse**: the phishing page is uploaded to a major cloud
storage service, inheriting that provider's reputation and TLS certificate, so
domain-based filters never fire. The URL fragment (`#...`) never reaches the server —
it is commonly used to carry the victim's encoded address so the page can be
personalized client-side.

A practical note on the challenge itself: the answer-format hint shows the exact
character count, which helps decide whether a question wants a full URL, a domain or
just a hostname.

## 4. Conclusions & Response
- Verdict: **phishing** (spoofed sender + compromised relay + malicious hosted page).
- Block the **full URL** at the proxy — blocking the domain or the serving IP (both the
  cloud provider's) is impossible without collateral damage; report the object to the
  provider's abuse team instead.
- Block/flag the sending IP and the Return-Path domain at the mail gateway.
- Takeaways: judge the sender by Return-Path/Received, never by From; query full URLs,
  not just domains, when a trusted hosting service is involved; SPF pass only proves the
  envelope domain authorized that server — not that the mail is what it claims to be.
