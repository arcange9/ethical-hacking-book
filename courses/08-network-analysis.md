# Course 08 — Network Analysis & Traffic

*Designed by Mukamyi Izere Arcange*

---

## Overview

Understanding traffic is the foundation of both attacking and defending. This course teaches packet capture, filtering, protocol analysis and traffic-based detection — the skills that separate technicians from analysts.

**Duration:** 2 weeks (5 hours/week) · **Level:** Beginner · **Book levels:** 1, 17 · **Prerequisites:** TCP/IP basics

## Learning Outcomes

1. Capture traffic with tcpdump and Wireshark
2. Write display filters that isolate specific conversations
3. Follow TCP streams and reconstruct application data
4. Identify suspicious patterns (port scans, beacons, exfiltration)
5. Explain how defenders use traffic analysis

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Capture fundamentals | Interfaces, promiscuous mode, pcap | tcpdump, Wireshark |
| 2 | Filtering | BPF capture filters vs display filters | tcpdump, TShark |
| 3 | Protocol deep-dives | DNS, HTTP, TLS handshakes, ARP | Wireshark |
| 4 | Stream reconstruction | Follow TCP/UDP streams, extract files | Wireshark, TShark |
| 5 | Scripted analysis | Parsing pcaps programmatically | Scapy, TShark |
| 6 | Attack detection | Scans, ARP spoofing, odd beacons | Wireshark, Ettercap (lab) |
| 7 | Defensive use | Baselines, IDS concepts | — |

## Hands-On Labs

1. **Lab 8.1** — Capture your own traffic during a lab scan; identify it in Wireshark.
2. **Lab 8.2** — Reconstruct an HTTP session and extract a downloaded file.
3. **Lab 8.3** — Write 10 display filters for common investigations.
4. **Lab 8.4** — Scapy: generate and analyse a custom packet.
5. **Lab 8.5** — Analyse a supplied pcap and write a 1-page incident note.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Filter accuracy | 30% |
| Analysis quality | 40% |
| Incident note clarity | 30% |

## Resources

- Book Levels 1 and 17
- Appendix G — Network Analysis table
- Wireshark sample captures (wiki)
