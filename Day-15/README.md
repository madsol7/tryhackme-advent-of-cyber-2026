# Day 15 – Advent of Cyber 2026

## Challenge overview

**Room:** Who turned out the lights? 

**Topic:** Network Traffic analysis

**Difficulty:** hard

**Date completed:** 16 December 2026

## Objectives ##
- Explain what a packet is and what a packet capture actually contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
- Spot an attacker's signature repeated across many packets
# Study notes

## Core terms

- **Packet:** one "envelope" of data with a source, destination and part of the payload. Large data is split and reassembled.
- **IP address:** the "from" and "to" on the envelope.
- **Protocol:** the language a packet speaks.
- **HTTP:** web pages and web control panels, carried over TCP.
- **DNS:** turns a name into an address.
- **TCP:** the reliable connection that carries HTTP.
- **PCAP:** raw recording of the packets seen at one capture point, in arrival order.
- **User-Agent:** header where the client names its own software.
- **Base64:** encoding, **not** encryption. Reversible with no key.

## Using Wireshark

- **Packet list (top):** No., Time, Source, Destination, Protocol, Info
- **Packet details (bottom left):** the selected packet, layer by layer
- **Raw bytes (bottom right):** not used in this room

Display filters change the view, not the file. The filter bar turns green when the syntax is valid.

Show only HTTP traffic:
http

Show requests for the login page:
http.request.uri == "/login"

Show requests from the attacker's client:
http.user_agent contains "GET-Bandits"


To reassemble requests and responses as readable text, right-click a request, then **Follow > HTTP Stream**.
**Method:** filter, then follow. Find the unauthorised login, note its User-Agent, filter on it, then read the streams.

## The incident
A non-browser client logged into the power grid admin page with a valid credential and cut the power.

- **Client:** `GET-Bandits/1.0`
- **Page:** `/admin/blackout`
- **Credentials:** `gridops:black0ut`
- **Flag:** `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`

## Key lessons

- **HTTP exposes logins.** A Base64 Authorization header can be decoded by anyone on the path, and Wireshark does it for you.
- **HTTPS hides the content.** Addresses and timing stay visible, and often the server name. The certificate is visible up to TLS 1.2 but encrypted in TLS 1.3.
- **User-Agents help triage, not attribution.** The client writes it, so it can say anything.
- **Handle evidence carefully.** Hash the original, work on a copy, and record which filters led to which conclusion.
- **Captures have limits.** One sees a single network segment, cannot read encrypted content without keys, and relies on the capture host's clock.

**Fixes:** TLS and a second factor on the admin interface, take the panel off the open internet, and log or capture anything that can switch things off.

## MITRE ATT&CK

This mapping is the write-up author's own, not the room's.

- **T1078 Valid Accounts:** real credential, no exploit.
- **T1071.001 Web Protocols:** attacker actions sent over HTTP.
- **T1489 Service Stop:** power cut from the admin page.
- **T1040 Network Sniffing:** the attacker technique that the SOC's capture mirrors.
- **T1592 Gather Victim Host Information:** weak fit, as it describes attackers profiling a victim, not defenders reading a User-Agent.

