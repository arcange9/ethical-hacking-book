# Course 01 — Reconnaissance & OSINT

*Designed by Mukamyi Izere Arcange*

---

## Overview

Reconnaissance is the first phase of every engagement: learning everything possible about the target using only public, lawful sources. This course teaches you to gather intelligence professionally, document it, and convert it into an attack surface map — before you touch a single scanning tool.

**Duration:** 3 weeks (6 hours/week) · **Level:** Beginner · **Book level:** 6 · **Prerequisites:** Networking basics, Linux command line

## Learning Outcomes

By the end of this course you will be able to:

1. Explain the difference between passive and active reconnaissance
2. Build a complete target profile from public sources only
3. Enumerate subdomains, hosts and technologies without alerting the target
4. Use Shodan to find exposed services and understand their risk
5. Document findings in a professional recon report

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Reconnaissance methodology | Passive vs active, scope, legal boundaries, OSINT ethics | — |
| 2 | Domain & DNS intelligence | WHOIS, DNS records, certificate transparency | WHOIS, dnsx |
| 3 | Subdomain discovery | Passive sources, brute force, verification | Subfinder, Amass |
| 4 | Host & technology fingerprinting | HTTP probing, tech detection, screenshots | httpx, EyeWitness |
| 5 | Internet-wide scanning | Shodan queries, exposed services, risk rating | Shodan |
| 6 | Email & employee intelligence | Harvesting public emails, pattern analysis | theHarvester |
| 7 | Link analysis | Relationship mapping, visual investigation | Maltego |
| 8 | Reporting recon findings | Structure, evidence, risk language | — |

## Hands-On Labs

1. **Lab 1.1** — Profile your own domain: WHOIS, DNS, certificate transparency.
2. **Lab 1.2** — Discover subdomains of a test domain using passive sources only.
3. **Lab 1.3** — Build a technology inventory with httpx and capture screenshots.
4. **Lab 1.4** — Shodan: find 5 exposed services in a test range and rate their risk.
5. **Lab 1.5** — Write a 2-page recon report with findings, evidence and recommendations.

> Use only domains you own or targets from authorized practice platforms (see Course 16).

## Assessment

| Criterion | Weight |
|-----------|--------|
| Recon report quality (structure, evidence, risk) | 40% |
| Subdomain discovery completeness | 25% |
| Shodan analysis accuracy | 20% |
| Ethics & scope compliance | 15% |

## Resources

- Book Level 6 — Reconnaissance
- Appendix G — Reconnaissance table
- OWASP Testing Guide (Information Gathering)
