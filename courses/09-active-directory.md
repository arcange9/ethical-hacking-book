# Course 09 — Active Directory Attacks

*Designed by Mukamyi Izere Arcange*

---

## Overview

Active Directory is the heart of most enterprise networks — and the most rewarding target. This advanced course covers AD fundamentals, enumeration, credential abuse, lateral movement and the defensive controls that stop each technique. All work happens in a dedicated lab domain.

**Duration:** 4 weeks (8 hours/week) · **Level:** Advanced · **Book level:** 16 · **Prerequisites:** Courses 05–06, Windows administration basics

## Learning Outcomes

1. Explain AD structure: domains, OUs, trusts, Kerberos
2. Enumerate AD with BloodHound and map attack paths
3. Execute Kerberos attacks in a lab (Kerberoasting, AS-REP)
4. Use Impacket and NetExec for controlled lateral movement
5. Detect and defend each technique

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | AD architecture | Domains, OUs, GPO, Kerberos basics | — |
| 2 | AD enumeration | Users, groups, trusts, sessions | NetExec, Kerbrute |
| 3 | Attack path mapping | Graph analysis of privileges | BloodHound, SharpHound |
| 4 | Kerberos attacks | Kerberoasting, AS-REP, delegation | Impacket, Rubeus |
| 5 | Credential extraction | LSASS, tickets, defensive view | Mimikatz (lab) |
| 6 | Certificate services | AD CS misconfigurations | Certipy |
| 7 | Lateral movement | SMB, WinRM, pass-the-hash | Impacket, NetExec |
| 8 | Poisoning & relay | NTLM relay concepts (lab) | Responder |
| 9 | Defensive controls | Tiering, LAPS, monitoring | — |

## Hands-On Labs

1. **Lab 9.1** — Build a small AD lab (2 DCs, 1 workstation).
2. **Lab 9.2** — BloodHound: find the shortest path to Domain Admin.
3. **Lab 9.3** — Kerberoast a service account and crack the ticket.
4. **Lab 9.4** — Certipy: identify a vulnerable template.
5. **Lab 9.5** — Write a defensive report mapping each technique to a control.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Path analysis accuracy | 30% |
| Technique execution (lab) | 30% |
| Defensive mapping | 25% |
| Documentation | 15% |

## Resources

- Book Level 16 — Active Directory
- Appendix G — Active Directory table
- Microsoft AD security best practices
