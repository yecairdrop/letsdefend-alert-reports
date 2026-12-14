# Challenge: Http Basic Auth (PCAP Analysis)

**Analyst:** Yakup Efe Çelebi
**Type:** Network traffic analysis with Wireshark (LetsDefend challenge, solved 7/7)
**Finding:** Basic Authentication credentials recovered in clear text from unencrypted HTTP traffic

## 1. Scenario

A log pointed to a possible attack against a web server and a packet capture
was provided for analysis: `webserver.em0.pcap` (65 packets). The file was
opened in Wireshark inside the challenge VM.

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

## 3. Findings

**GET requests.** `http.request.method == "GET"` leaves 5 of the 65 packets
(frames 12, 21, 37, 47, 57). The requests examined come from client
192.168.63.20 and ask for `/` with `Host: 192.168.63.100`, over port 80.

**Client.** The `User-Agent` header shows a text-mode browser:

```
User-Agent: Lynx/2.8.7rel.1 libwww-FM/2.14 SSL-MM/1.4.1 OpenSSL/0.9.8n
```

**Server.** The `Server` header in the responses identifies the stack:

| Item | Value |
|---|---|
| Web server | Apache/2.2.15 |
| Operating system | FreeBSD |
| OpenSSL | OpenSSL/0.9.8n |

The User-Agent also contains an OpenSSL version, but that one belongs to the
client. The server's version has to be read from the `Server` header — in this
capture the two happen to match.

**Credentials.** The first GET (frame 12) carries no `Authorization` header.
The next one (frame 21) does:

```
Authorization: Basic d2ViYWRtaW46VzNiNERtMW4=
```

Wireshark decodes the value directly under the header as
`Credentials: webadmin:W3b4Dm1n`.

| Item | Value |
|---|---|
| Username | `webadmin` |
| Password | `W3b4Dm1n` |

## 4. Answers

| # | Question | Answer |
|---|---|---|
| 1 | How many HTTP GET requests are in the pcap? | 5 |
| 2 | Server operating system | FreeBSD |
| 3 | Web server software and version | Apache/2.2.15 |
| 4 | OpenSSL version on the server | OpenSSL/0.9.8n |
| 5 | Client user-agent | Lynx/2.8.7rel.1 libwww-FM/2.14 SSL-MM/1.4.1 OpenSSL/0.9.8n |
| 6 | Basic Authentication username | webadmin |
| 7 | Basic Authentication password | W3b4Dm1n |

## 5. Why This Matters

- **Base64 is encoding, not encryption.** There is no key. Anyone who sees the
  header can reverse it, and Wireshark does so automatically.
- **Basic Auth is only as safe as the transport.** Over plain HTTP (port 80,
  as here) the credentials travel readable in every authenticated request.
  Anyone able to capture traffic on the path gets the password.
- **The `Server` header helps attackers too.** Exact product and version
  numbers tell an attacker which known vulnerabilities to try. Apache 2.2.15
  and OpenSSL 0.9.8n are both long out of support.

## 6. Recommendations

- Serve the site over HTTPS only and redirect HTTP to HTTPS.
- Rotate the exposed `webadmin` password; treat it as compromised.
- Reduce the detail in the `Server` header (`ServerTokens Prod` in Apache).
- Upgrade the outdated Apache and OpenSSL versions.

## 7. Lessons Learned

- A pcap holds what a log only summarizes: full headers and payloads, not just
  URL, status and size.
- Decide which side of the conversation holds the answer before opening any
  packet, then let a display filter find it.
- "Follow → HTTP Stream" shows a request and its response together, which is
  the quickest way to read both sides of one exchange.
