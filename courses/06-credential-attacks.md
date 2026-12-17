# Course 06 — Credential Attacks

*Designed by Mukamyi Izere Arcange*

---

## Overview

Credentials are the keys to most environments. This course covers password theory, hash cracking, online authentication attacks, and wordlist generation — always within authorized lab scope, and always with an understanding of defensive countermeasures.

**Duration:** 3 weeks (6 hours/week) · **Level:** Intermediate · **Book levels:** 4, 7, 10 · **Prerequisites:** Linux basics, hashing fundamentals

## Learning Outcomes

1. Explain hashing, salting and why password storage matters
2. Crack common hash types with Hashcat and John
3. Perform controlled online attacks against lab services
4. Build targeted wordlists from public information
5. Recommend defensive controls (MFA, lockout, policy)

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Password theory | Hashing, salting, entropy, storage | — |
| 2 | Offline hash cracking | Hashcat modes, rules, GPU basics | Hashcat |
| 3 | John the Ripper workflows | Auto-detection, formats, wordlists | John the Ripper |
| 4 | Online authentication attacks | Hydra against lab SSH/FTP/HTTP | Hydra |
| 5 | Parallel authentication testing | Medusa patterns, throttling awareness | Medusa |
| 6 | Wordlist generation | Targeted lists from recon data | CeWL, Crunch |
| 7 | Defensive perspective | Lockout, MFA, monitoring, policy | — |

## Hands-On Labs

1. **Lab 6.1** — Crack 10 sample hashes (MD5, SHA1, NTLM) with Hashcat.
2. **Lab 6.2** — John: crack a password-protected archive in the lab.
3. **Lab 6.3** — Hydra against a lab SSH service with a small wordlist.
4. **Lab 6.4** — CeWL a lab site and build a targeted wordlist.
5. **Lab 6.5** — Design a password policy for a small organisation.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Cracking efficiency | 30% |
| Methodology & documentation | 30% |
| Defensive recommendations | 25% |
| Ethics & scope compliance | 15% |

## Resources

- Book Levels 4, 7, 10
- Appendix G — Credential Attacks table
- Have I Been Pwned (defensive awareness)
