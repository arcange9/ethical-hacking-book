# Course 07 — Wireless Security

*Designed by Mukamyi Izere Arcange*

---

## Overview

Wi-Fi is everywhere and frequently the weakest link. This course teaches wireless fundamentals, monitoring, WPA/WPA2 analysis, and hands-on assessment in a legal lab (your own network or a purpose-built practice SSID), plus how to defend networks properly.

**Duration:** 3 weeks (6 hours/week) · **Level:** Intermediate · **Book level:** 12 · **Prerequisites:** Networking basics, Linux

## Learning Outcomes

1. Explain 802.11 frames, channels and encryption types
2. Put an adapter into monitor mode and capture traffic
3. Capture and analyse WPA/WPA2 handshakes in a lab
4. Identify rogue APs and weak configurations
5. Recommend defensive wireless architecture

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | 802.11 fundamentals | Frames, channels, bands, encryption | — |
| 2 | Monitor mode & capture | Adapter setup, channel hopping | Aircrack-ng |
| 3 | Handshake capture | WPA/WPA2 4-way handshake in lab | Aircrack-ng, hcxdumptool |
| 4 | Cracking workflows | Dictionary attacks on captured handshakes | Aircrack-ng, Hashcat |
| 5 | Wireless surveying | Networks, clients, signal mapping | Kismet, Wifite |
| 6 | WPS & legacy weaknesses | Why WPS should be disabled | Reaver |
| 7 | Rogue AP awareness | Evil twin concepts, detection | Bettercap |
| 8 | Defensive design | WPA3, segmentation, monitoring | — |

## Hands-On Labs

1. **Lab 7.1** — Set up a practice SSID and capture its handshake.
2. **Lab 7.2** — Crack the lab handshake with a supplied wordlist.
3. **Lab 7.3** — Survey your area with Kismet; map channels and encryption.
4. **Lab 7.4** — Demonstrate why WPS is risky on a lab router.
5. **Lab 7.5** — Write wireless hardening recommendations for a small office.

> Only capture traffic from networks you own. Intercepting others' traffic is illegal.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Capture & analysis accuracy | 35% |
| Cracking workflow | 25% |
| Defensive recommendations | 25% |
| Legal compliance | 15% |

## Resources

- Book Level 12 — Wireless
- Appendix G — Wireless Security table
