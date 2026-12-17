# Course 05 — Privilege Escalation

*Designed by Mukamyi Izere Arcange*

---

## Overview

Most compromises start with a low-privilege foothold. This course teaches systematic privilege escalation on Linux and Windows: enumerating the host, identifying misconfigurations, and using them to reach administrative access in lab environments.

**Duration:** 3 weeks (6 hours/week) · **Level:** Intermediate · **Book level:** 11 · **Prerequisites:** Course 04, Linux and Windows basics

## Learning Outcomes

1. Run automated enumeration and interpret its output
2. Identify SUID, sudo, cron and service misconfigurations on Linux
3. Identify service, token and registry weaknesses on Windows
4. Explain kernel exploit selection and risk
5. Document an escalation path clearly

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Enumeration mindset | What to look for, where, in what order | — |
| 2 | Linux enumeration | SUID, sudo -l, cron, capabilities, PATH | LinPEAS |
| 3 | Linux exploit suggestion | Kernel versions, exploit matching | Linux-Exploit-Suggester |
| 4 | Windows enumeration | Services, permissions, tokens, AV posture | WinPEAS |
| 5 | Windows privilege paths | Unquoted paths, weak services, registry | PowerUp |
| 6 | Cross-platform checks | Automated multi-check tools | BeRoot |
| 7 | Reporting escalation | Evidence, impact, remediation | — |

## Hands-On Labs

1. **Lab 5.1** — LinPEAS on a vulnerable VM; find 3 escalation vectors.
2. **Lab 5.2** — Exploit a SUID misconfiguration and capture root proof.
3. **Lab 5.3** — WinPEAS on a Windows lab VM; enumerate service permissions.
4. **Lab 5.4** — PowerUp: find and exploit an unquoted service path.
5. **Lab 5.5** — Write an escalation report with the full chain.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Vector discovery | 40% |
| Successful escalation (lab) | 30% |
| Documentation & remediation | 30% |

## Resources

- Book Level 11 — Privilege Escalation
- Appendix G — Privilege Escalation table
- GTFOBins and LOLBAS (Course 17)
