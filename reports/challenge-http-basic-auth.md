# Challenge: Http Basic Auth (PCAP Analysis)

**Analyst:** Yakup Efe Çelebi
**Type:** Network traffic analysis with Wireshark (LetsDefend challenge, solved 7/7)
**Finding:** Basic Authentication credentials recovered in clear text from unencrypted HTTP traffic

> This writeup documents the method, not the answer key. Exact answer values
> are left out on purpose so the challenge stays a challenge.

## 1. Scenario

A log pointed to a possible attack against a web server and a packet capture
was provided for analysis: `webserver.em0.pcap` (65 packets). The file was
opened in Wireshark inside the challenge VM.

The seven questions cover three things: how much HTTP activity the capture
holds, what the client and the server reveal about themselves, and which
credentials were used to log in.

## 2. Approach

Instead of clicking through packets, each question was reduced to two steps:

1. **Who states this information — the client or the server?**
   Client facts are in requests, server facts are in responses.
2. **Which HTTP header carries it?** Then filter for that header.

| Looking for | Stated by | Header | Wireshark filter |
|---|---|---|---|
| Number of GET requests | Client | request line | `http.request.method == "GET"` |
| Client software | Client | `User-Agent` | `http.request` |
| Login credentials | Client | `Authorization` | `http.authorization` |
| Server software, OS, OpenSSL | Server | `Server` | `http.server` |

## 3. Walkthrough

**Counting GET requests.** Applying `http.request.method == "GET"` and reading
the "Displayed" counter in the status bar gives the number directly — no
manual counting.

**Identifying the client.** Opening any request and expanding the *Hypertext
Transfer Protocol* section shows the `User-Agent` header. Here it identifies a
text-mode browser together with the libraries it was built against.

**Identifying the server.** The server describes itself in the `Server`
response header. One line gives the web server product and version, the
operating system (in parentheses) and the OpenSSL build.

A detail worth noting: the client's `User-Agent` also contains an OpenSSL
version. That one belongs to the client. The question asks about the server,
so the value has to come from the `Server` header.

**Recovering the credentials.** The first request in the capture has no
`Authorization` header. A later request does:

```
Authorization: Basic <base64 string>
```

Expanding that header in Wireshark shows a decoded `Credentials:` line in the
form `username:password`. No cracking and no external tool is needed.

## 4. Why This Matters

- **Base64 is encoding, not encryption.** There is no key. Anyone who sees the
  header can reverse it, and Wireshark does so automatically.
- **Basic Auth is only as safe as the transport.** Over plain HTTP (port 80,
  as here) the credentials travel readable in every authenticated request.
  Anyone able to capture traffic on the path gets the password.
- **The `Server` header helps attackers too.** Exact product and version
  numbers tell an attacker which known vulnerabilities to try. The versions
  exposed in this capture are long out of support.

## 5. Recommendations

- Serve the site over HTTPS only and redirect HTTP to HTTPS.
- Rotate the exposed account's password; treat it as compromised.
- Reduce the detail in the `Server` header (`ServerTokens Prod` in Apache).
- Upgrade the outdated web server and OpenSSL versions.

## 6. Lessons Learned

- A pcap holds what a log only summarizes: full headers and payloads, not just
  URL, status and size.
- Decide which side of the conversation holds the answer before opening any
  packet, then let a display filter find it.
- "Follow → HTTP Stream" shows a request and its response together, which is
  the quickest way to read both sides of one exchange.
