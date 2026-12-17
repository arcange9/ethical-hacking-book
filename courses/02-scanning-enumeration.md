# Course 02 — Scanning & Enumeration

*Designed by Mukamyi Izere Arcange*

---

## Overview

Scanning converts a list of hosts into a map of services, versions and weaknesses. This course covers host discovery, port scanning at scale, service enumeration and vulnerability identification — with a strong emphasis on accuracy and stealth awareness.

**Duration:** 3 weeks (6 hours/week) · **Level:** Beginner · **Book level:** 7 · **Prerequisites:** Course 01, TCP/IP fundamentals

## Learning Outcomes

1. Choose the right scan type for a scenario (SYN, connect, UDP, version)
2. Interpret Nmap output and identify services from banners
3. Scan large ranges efficiently with Masscan and RustScan
4. Enumerate SMB, SNMP and other common services
5. Run a vulnerability scan and triage false positives

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Host discovery & port theory | TCP/UDP, states, scan types | Nmap |
| 2 | Nmap mastery | Scripting engine, timing, output formats | Nmap |
| 3 | High-speed scanning | Internet-scale scanning, rate limits | Masscan, RustScan |
| 4 | Service enumeration | Banners, version detection, OS fingerprinting | Nmap, Netcat |
| 5 | SMB & Windows enumeration | Shares, users, null sessions | enum4linux |
| 6 | SNMP enumeration | Community strings, device info | SNMPwalk |
| 7 | Vulnerability scanning | Authenticated vs unauthenticated, triage | OpenVAS, Nessus |
| 8 | Reporting scan results | Prioritisation, false-positive handling | — |

## Hands-On Labs

1. **Lab 2.1** — Full TCP scan of your lab subnet; compare SYN vs connect timing.
2. **Lab 2.2** — Nmap NSE scripts against Metasploitable; catalogue findings.
3. **Lab 2.3** — Masscan a /24 and compare results with Nmap.
4. **Lab 2.4** — Enumerate SMB on a Windows lab VM; document shares and users.
5. **Lab 2.5** — OpenVAS scan + triage: confirm or dismiss 10 findings.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Scan accuracy & coverage | 30% |
| Service identification | 25% |
| Vulnerability triage quality | 30% |
| Documentation | 15% |

## Resources

- Book Level 7 — Enumeration
- Appendix G — Scanning & Enumeration table
- Nmap documentation and NSE script library
