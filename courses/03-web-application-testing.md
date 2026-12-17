# Course 03 — Web Application Testing

*Designed by Mukamyi Izere Arcange*

---

## Overview

Most modern breaches start in a web application. This course teaches the OWASP-aligned methodology: mapping an application, finding input points, testing for injection and access-control flaws, and reporting them clearly. It is the highest-value skill in this book.

**Duration:** 4 weeks (8 hours/week) · **Level:** Intermediate · **Book levels:** 8–9 · **Prerequisites:** HTTP basics, Course 02

## Learning Outcomes

1. Map an application's attack surface systematically
2. Intercept and modify requests with Burp Suite
3. Test for SQL injection, XSS, command injection and broken access control
4. Discover hidden content with directory and parameter fuzzing
5. Produce a professional web vulnerability report with CVSS ratings

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Web fundamentals for testers | HTTP, cookies, sessions, same-origin | Burp Suite |
| 2 | Proxy setup & traffic analysis | Interception, repeater, intruder | Burp Suite, ZAP |
| 3 | Content discovery | Directories, files, backups, vhosts | Gobuster, ffuf, Dirsearch |
| 4 | Injection attacks | SQLi, command injection, payload crafting | SQLmap, Commix |
| 5 | Cross-site scripting | Reflected, stored, DOM; filter bypass | XSStrike, Burp |
| 6 | Access control & auth flaws | IDOR, privilege escalation, session issues | Burp, Arjun |
| 7 | CMS & platform testing | WordPress enumeration and known issues | WPScan, Nikto |
| 8 | Template scanning at scale | Automated checks, false-positive review | Nuclei |
| 9 | Reporting & remediation | CVSS, PoC evidence, fix guidance | — |

## Hands-On Labs

1. **Lab 3.1** — Set up Burp with a browser; capture a full login flow.
2. **Lab 3.2** — DVWA: exploit low, medium and high SQL injection.
3. **Lab 3.3** — Juice Shop: find and exploit 5 XSS vectors.
4. **Lab 3.4** — Content discovery on a lab app; find admin panel and backups.
5. **Lab 3.5** — Write a full web assessment report for Juice Shop with 10 findings.

> Practice targets: DVWA, Juice Shop, bWAPP, PortSwigger Academy labs (Course 16).

## Assessment

| Criterion | Weight |
|-----------|--------|
| Vulnerability discovery breadth | 35% |
| Exploitation accuracy & evidence | 30% |
| Report quality & remediation advice | 25% |
| Ethics & scope compliance | 10% |

## Resources

- Book Levels 8–9 — Web Hacking, Web Tools
- Appendix G — Web Application Testing table
- OWASP Top 10 and OWASP Testing Guide
- PortSwigger Web Security Academy
