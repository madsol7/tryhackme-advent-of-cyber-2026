# Day 18 – Advent of Cyber 2026

## Challenge overview

**Room:** Casing the Joint

**Topic:** Enumeration - Nmap

**Difficulty:** easy

**Date completed:** 21 December 2026

## Objectives ##
- By the end of this room, you'll be able to:

Run a basic TCP port scan with nmap and interpret the results
Use -p- to scan all 65535 TCP ports
Detect service names and version strings with -sV
Grab a raw service banner using netcat (nc)
Run a UDP scan with nmap -sU and understand why it behaves differently
Perform a port knock sequence to open a gated TCP port
# Study notes
Port scanning finds which ports on a target are reachable and what is listening behind them. Think of an apartment building: each port is a door, and an answer means someone is home.
State	Meaning
open	A service is listening
closed	Reachable, but nothing is listening
filtered	A firewall is blocking the probe, so Nmap can’t tell
open|filtered	No reply, so it could be either (common with UDP)
Workflow: default scan, full port scan, read the web pages, check versions, grab banners, check UDP, then act on what you found.
Only scan systems you own or have permission to test.
## Commands
nmap <IP>	Scans the 1,000 most common TCP ports
nmap -p- <IP>	Scans all 65,535 TCP ports (slower)
nmap -p 8080 <IP>	Scans one port
nmap -sV -p 8080 <IP>	Identifies the service and version
sudo nmap -sUVC -p 40311 <IP>	UDP scan, version detection, default scripts
nmap -Pn -n -p <port> <IP>	Skips host discovery (-Pn) and DNS lookup (-n)
nc <IP> <port>	Connects with netcat to read the banner
curl http://<IP>	Fetches a web page’s source
## Key techniques
Default vs full scan. The default scan is quick but misses unusual ports. The SERVICE column is only a guess based on the port number.
Version detection (-sV). Sends probes to find out what is really running. Look up the version in CVE databases: attackers use this to find weak points, and defenders use it to decide what to patch.
Web recon. Check page source (right-click, View Source) for comments and notices that leak information.
Banner grabbing. Connect directly and read what the service sends. Banners can leak sensitive data such as credentials. Press Ctrl+C to disconnect.
TCP vs UDP. TCP uses a handshake. UDP is connectionless, so scans are slower and less certain.
Port knocking. Hitting closed ports in a set order makes the firewall temporarily open a hidden port for your IP address only. Order and timing matter.
