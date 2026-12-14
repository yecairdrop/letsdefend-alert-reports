# Challenge: Phishing Email (German PayPal Lure)

**Analyst:** Yakup Efe Çelebi
**Type:** Email header & URL analysis (LetsDefend DFIR challenge, solved 5/5)
**Verdict: PHISHING** — spoofed PayPal mail abusing Google Cloud Storage to host the phishing page

## 1. Scenario
The victim's address was leaked and received a German-language mail posing as PayPal
("Um die Lieferung zu aktivieren..." — asking the user to click a link to "activate delivery").
The `.eml` file was analyzed in an isolated VM (archive password-protected, standard
`infected` convention) using Thunderbird's message source view. No link was opened on the host.

## 2. Header Analysis
- **From** displays a PayPal-style sender — attacker-controlled text, worth nothing on its own.
- **Return-Path:** `bounce@rjttznyzjjzydnillquh.designclub.uk.com` — a randomly generated
  subdomain with no relation to PayPal. From/Return-Path mismatch = spoofing indicator #1.
- **Received:** `from foresthillrestaurant.com (capchrist.org [134.195.196.43]) by mx.google.com` —
  the mail physically originated from a restaurant website's server (likely compromised),
  not from PayPal infrastructure. Indicator #2.
- **Received-SPF: pass** for `designclub.uk.com`, designating **134.195.196[.]43** as permitted sender.
  Key lesson: **SPF pass does not mean the mail is clean.** SPF validates the envelope
  (Return-Path) domain — the attacker's own domain, whose SPF record they control. The
  From-domain alignment check is DMARC's job, and PayPal's domain is nowhere in this chain.

## 3. URL Analysis
Body link: `https://storage.googleapis[.]com/hqyoqzatqthj/aemmfcylvxeo.html#<encoded blob>`

| Lookup | VirusTotal result | Meaning |
|---|---|---|
| Domain `storage.googleapis.com` | **0/92 clean** (22-year-old Google domain, top-1K) | The domain itself is legitimate |
| **Full URL** (with path) | **7/92** — Phishing (Fortinet, Forcepoint), Malware (BitDefender, G-Data), Malicious (Webroot) | The hosted file is the threat |

This is **legitimate service abuse**: the phishing HTML is uploaded to Google Cloud Storage,
inheriting Google's reputation and TLS certificate, so domain-based filters never fire.
The URL fragment (`#...`) never reaches the server — commonly used to carry the victim's
encoded address to personalize the phishing page client-side.

## 4. Conclusions & Response
- Verdict: **phishing** (spoofed sender + compromised relay + malicious hosted page).
- Block the **full URL** at the proxy — blocking the domain or the serving IP (both Google's)
  is impossible without collateral damage; report the object to Google abuse instead.
- Block/flag the sending IP 134.195.196[.]43 and the Return-Path domain at the mail gateway.
- Takeaways: judge the sender by Return-Path/Received, never by From; query full URLs,
  not just domains, when a trusted hosting service is involved; SPF pass only proves
  the envelope domain authorized that server — not that the mail is what it claims to be.
