# Appendix G — ETHICAL HACKING TOOLS REFERENCE

*Designed by Mukamyi Izere Arcange*

---

## How to Use This Appendix

This appendix is a complete, deduplicated reference for the 100+ tools most commonly used in ethical hacking and security testing. Every tool is mapped to:

- **Category** — the phase of an engagement where it belongs
- **License** — Open Source, Free, Freemium, or Commercial
- **Difficulty** — Beginner, Intermediate, or Advanced
- **Book Level** — where the related concepts are taught in this book

> **ETHICS:** Every tool in this appendix is listed for education and authorized security testing. Use them only on systems you own or have explicit written permission to test. Running these tools against systems without authorization is illegal in most countries, including Rwanda under the Law on Cybersecurity (Law No. 60/2018).

> **IMPORTANT:** "Commercial" tools often have free community editions (Burp Suite, Nessus, IDA). You do not need to buy anything to complete this book — see the Free Starter Stack at the end.

---

## Part 1 — Learning Roadmap: Which Tools, In Which Order

Do not try to learn 100 tools at once. Learn them in the same order as the book's levels. Each stage builds on the previous one.

```
┌──────────────────────────────────────────────────────────┐
│              TOOL LEARNING ROADMAP                        │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  STAGE 1 — Foundations (Levels 0–2)                        │
│  Kali Linux · Parrot OS · VirtualBox · Netcat · tcpdump    │
│  Wireshark · WHOIS                                         │
│       ↓                                                    │
│  STAGE 2 — Automation (Level 3)                            │
│  Python · Scapy                                            │
│       ↓                                                    │
│  STAGE 3 — Reconnaissance (Level 6)                        │
│  Shodan · theHarvester · Amass · Subfinder · httpx · dnsx  │
│  naabu · EyeWitness · Maltego · Recon-ng · SpiderFoot      │
│  Sherlock · Holehe · GHunt · PhoneInfoga                   │
│       ↓                                                    │
│  STAGE 4 — Scanning & Enumeration (Level 7)                │
│  Nmap · Masscan · RustScan · enum4linux · SNMPwalk         │
│  OpenVAS · Nessus                                          │
│       ↓                                                    │
│  STAGE 5 — Web Security (Levels 8–9)                       │
│  Burp Suite · OWASP ZAP · Nikto · Gobuster · ffuf          │
│  Dirsearch · Nuclei · WPScan · XSStrike · Arjun            │
│       ↓                                                    │
│  STAGE 6 — Exploitation (Level 10)                         │
│  Metasploit · Searchsploit · SQLmap · Commix · BeEF        │
│  RouterSploit · Evil-WinRM                                 │
│       ↓                                                    │
│  STAGE 7 — Privilege Escalation (Level 11)                 │
│  LinPEAS · WinPEAS · Linux-Exploit-Suggester · PowerUp     │
│       ↓                                                    │
│  STAGE 8 — Credentials & Wireless (Levels 4, 12)           │
│  Hashcat · John the Ripper · Hydra · Medusa · CeWL         │
│  Crunch · Aircrack-ng · Kismet · Wifite · Bettercap        │
│       ↓                                                    │
│  STAGE 9 — Social Engineering (Level 13)                   │
│  SET · Gophish · King Phisher                              │
│       ↓                                                    │
│  STAGE 10 — Reverse Engineering (Levels 14–15)             │
│  Ghidra · x64dbg · Radare2 · Cutter · IDA Free             │
│       ↓                                                    │
│  STAGE 11 — Active Directory (Level 16)                    │
│  BloodHound · SharpHound · NetExec · Impacket · Certipy    │
│  Rubeus · Mimikatz · Responder · Kerbrute                  │
│       ↓                                                    │
│  STAGE 12 — Cloud & DevSecOps (Level 18)                   │
│  ScoutSuite · Prowler · Pacu · Trivy · Checkov · Dockle    │
│  kube-bench · kube-hunter · Docker Bench                   │
│       ↓                                                    │
│  STAGE 13 — Reporting & Practice (all levels)              │
│  CherryTree · Obsidian · Dradis · Ghostwriter · Serpico    │
│  TryHackMe · Hack The Box · PortSwigger Academy · VulnHub  │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### Suggested Pacing

| Stage | Tools to master | Realistic time |
|-------|-----------------|----------------|
| 1 | Kali, VirtualBox, Netcat, Wireshark, tcpdump | 2–3 weeks |
| 2 | Python, Scapy | 3–4 weeks |
| 3 | Shodan, theHarvester, Subfinder, httpx | 2–3 weeks |
| 4 | Nmap, RustScan, enum4linux, OpenVAS | 3–4 weeks |
| 5 | Burp Suite, ZAP, ffuf, Gobuster, Nuclei | 4–6 weeks |
| 6 | Metasploit, SQLmap, Searchsploit | 4 weeks |
| 7 | LinPEAS, WinPEAS, PowerUp | 2–3 weeks |
| 8 | Hashcat, John, Hydra, Aircrack-ng | 3–4 weeks |
| 9 | SET, Gophish | 1–2 weeks |
| 10 | Ghidra, x64dbg, Radare2 | 6+ weeks |
| 11 | BloodHound, Impacket, NetExec | 4–6 weeks |
| 12 | Trivy, Prowler, kube-bench | 3–4 weeks |
| 13 | CherryTree, Obsidian + labs | ongoing |

---

## Part 2 — Master Comparison Tables

### Reconnaissance

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Shodan | Internet-wide device/service search engine | Freemium | 6 | Beginner |
| theHarvester | Email, subdomain, and name harvesting | Open Source | 6 | Beginner |
| Maltego | Visual link analysis and OSINT graphing | Freemium | 6 | Intermediate |
| Amass | Subdomain enumeration and asset mapping | Open Source | 6 | Intermediate |
| Subfinder | Fast passive subdomain discovery | Open Source | 6 | Beginner |
| WHOIS | Domain registration lookup | Free (built-in) | 1 | Beginner |
| Nuclei | Template-based vulnerability scanner | Open Source | 6–9 | Intermediate |
| httpx | HTTP probing and technology fingerprinting | Open Source | 6 | Beginner |
| dnsx | DNS toolkit for bulk resolution | Open Source | 6 | Intermediate |
| naabu | Fast port scanner (ProjectDiscovery) | Open Source | 6–7 | Beginner |
| EyeWitness | Website screenshot and header capture | Open Source | 6 | Beginner |

### Scanning & Enumeration

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Nmap | Port scanning, service/OS detection, NSE scripts | Open Source | 7 | Beginner |
| Masscan | Internet-scale port scanning | Open Source | 7 | Intermediate |
| RustScan | Ultra-fast port discovery (feeds Nmap) | Open Source | 7 | Beginner |
| enum4linux | Windows/Samba enumeration | Open Source | 7 | Intermediate |
| SNMPwalk | SNMP data enumeration | Open Source | 7 | Intermediate |
| Netcat | TCP/UDP swiss army knife, banners, shells | Open Source | 1–2 | Beginner |
| Nessus | Commercial vulnerability scanner | Commercial | 7 | Intermediate |
| OpenVAS | Open-source vulnerability scanner (Greenbone) | Open Source | 7 | Intermediate |

### Web Application Testing

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Burp Suite | Intercepting proxy, scanner, repeater, intruder | Freemium | 9 | Intermediate |
| OWASP ZAP | Open-source intercepting proxy and scanner | Open Source | 9 | Beginner |
| Nikto | Web server misconfiguration scanner | Open Source | 9 | Beginner |
| Gobuster | Directory/DNS/vhost brute forcing | Open Source | 9 | Beginner |
| ffuf | Fast fuzzing (directories, parameters, vhosts) | Open Source | 9 | Intermediate |
| Dirsearch | Web path discovery | Open Source | 9 | Beginner |
| Nuclei | Template-based web vulnerability checks | Open Source | 9 | Intermediate |
| WPScan | WordPress vulnerability scanner | Freemium | 9 | Beginner |
| XSStrike | XSS detection and payload generation | Open Source | 8–9 | Intermediate |
| Arjun | HTTP parameter discovery | Open Source | 9 | Intermediate |

### Exploitation

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Metasploit | Exploit framework, payloads, sessions | Open Source | 10 | Intermediate |
| Searchsploit | Offline Exploit-DB search | Open Source | 10 | Beginner |
| BeEF | Browser exploitation framework | Open Source | 10 | Advanced |
| SQLmap | Automated SQL injection | Open Source | 8–10 | Intermediate |
| Commix | Automated OS command injection | Open Source | 10 | Intermediate |
| RouterSploit | Embedded device exploitation | Open Source | 10 | Advanced |
| Empire | Post-exploitation C2 framework | Open Source | 10 | Advanced |
| Covenant | .NET C2 framework | Open Source | 10 | Advanced |
| Sliver | Modern C2 framework (red team) | Open Source | 10 | Advanced |
| Evil-WinRM | WinRM shell for authorized pentests | Open Source | 10–16 | Intermediate |

### Privilege Escalation

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| LinPEAS | Linux privilege escalation enumeration | Open Source | 11 | Beginner |
| WinPEAS | Windows privilege escalation enumeration | Open Source | 11 | Beginner |
| Linux-Exploit-Suggester | Kernel exploit suggestion from uname | Open Source | 11 | Beginner |
| PowerUp | PowerShell Windows privesc checks | Open Source | 11 | Intermediate |
| BeRoot | Privesc misconfiguration checker (Win/Linux) | Open Source | 11 | Intermediate |

### Credential Attacks

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Hashcat | GPU-accelerated password cracking | Open Source | 4, 11 | Intermediate |
| John the Ripper | Password hash cracking | Open Source | 4 | Intermediate |
| Hydra | Online password brute forcing | Open Source | 7–10 | Intermediate |
| Medusa | Parallel online credential attacks | Open Source | 7–10 | Intermediate |
| CeWL | Custom wordlist generation from websites | Open Source | 7 | Beginner |
| Crunch | Wordlist generator | Open Source | 7 | Beginner |

### Wireless Security

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Aircrack-ng | Wi-Fi capture, handshake cracking | Open Source | 12 | Intermediate |
| Kismet | Wireless detection, sniffing, IDS | Open Source | 12 | Intermediate |
| Wifite | Automated wireless auditing | Open Source | 12 | Beginner |
| Bettercap | MITM, Wi-Fi, BLE, network attacks | Open Source | 12–13 | Advanced |
| Reaver | WPS PIN auditing | Open Source | 12 | Intermediate |
| hcxdumptool | PMKID/handshake capture for Hashcat | Open Source | 12 | Advanced |

### Network Analysis

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Wireshark | GUI packet capture and protocol analysis | Open Source | 1–2, 17 | Beginner |
| tcpdump | CLI packet capture | Open Source | 1–2 | Beginner |
| Ettercap | MITM and protocol analysis | Open Source | 12–13 | Intermediate |
| Bettercap | Modern MITM and network recon | Open Source | 12–13 | Advanced |
| TShark | Wireshark's CLI engine | Open Source | 2 | Intermediate |
| Scapy | Python packet crafting and analysis | Open Source | 3 | Intermediate |

### Active Directory

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| BloodHound | AD attack-path graph analysis | Open Source | 16 | Intermediate |
| SharpHound | BloodHound data collector (.NET) | Open Source | 16 | Intermediate |
| NetExec | Network service exploitation (successor to CrackMapExec) | Open Source | 16 | Intermediate |
| Impacket | Python AD/SMB/Kerberos toolkit | Open Source | 16 | Advanced |
| Certipy | AD Certificate Services (ADCS) auditing | Open Source | 16 | Advanced |
| Rubeus | Kerberos abuse toolkit | Open Source | 16 | Advanced |
| Mimikatz | Credential extraction (authorized testing) | Open Source | 16 | Advanced |
| Responder | LLMNR/NBT-NS/mDNS poisoning | Open Source | 16 | Intermediate |
| Kerbrute | Kerberos user enumeration and spraying | Open Source | 16 | Intermediate |

### Social Engineering

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Social-Engineer Toolkit (SET) | Phishing and payload delivery framework | Open Source | 13 | Intermediate |
| Gophish | Phishing campaign platform for awareness tests | Open Source | 13 | Intermediate |
| King Phisher | Phishing simulation and awareness | Open Source | 13 | Intermediate |

### Cloud Security

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| ScoutSuite | Multi-cloud security posture audit | Open Source | 18 | Intermediate |
| Prowler | AWS/Azure/GCP security assessment | Open Source | 18 | Intermediate |
| Pacu | AWS exploitation framework | Open Source | 18 | Advanced |
| Trivy | Container/IaC vulnerability scanner | Open Source | 18 | Beginner |
| kube-hunter | Kubernetes penetration testing | Open Source | 18 | Intermediate |
| kube-bench | Kubernetes CIS benchmark checks | Open Source | 18 | Beginner |

### Reverse Engineering

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Ghidra | NSA decompiler and disassembler | Open Source | 14 | Advanced |
| IDA Free | Industry-standard disassembler (free edition) | Freemium | 14 | Advanced |
| x64dbg | Windows debugger for binaries | Open Source | 14 | Advanced |
| Radare2 | CLI reverse engineering framework | Open Source | 14 | Advanced |
| Cutter | GUI for Radare2 | Open Source | 14 | Intermediate |
| Binary Ninja | Modern reversing platform | Commercial | 14 | Advanced |

### OSINT

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| SpiderFoot | Automated OSINT reconnaissance | Open Source | 6 | Intermediate |
| Sherlock | Username search across platforms | Open Source | 6 | Beginner |
| Recon-ng | Modular OSINT framework | Open Source | 6 | Intermediate |
| PhoneInfoga | Phone number OSINT | Open Source | 6 | Beginner |
| GHunt | Google account OSINT | Open Source | 6 | Intermediate |
| Holehe | Email registration checker | Open Source | 6 | Beginner |

### Containers & DevSecOps

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Trivy | Image, filesystem, and IaC scanning | Open Source | 18 | Beginner |
| Dockle | Container image linting | Open Source | 18 | Beginner |
| kube-bench | Kubernetes benchmark hardening | Open Source | 18 | Beginner |
| kube-hunter | Kubernetes attack-surface discovery | Open Source | 18 | Intermediate |
| Docker Bench | Docker CIS benchmark checks | Open Source | 18 | Beginner |
| Checkov | IaC static analysis (Terraform, K8s) | Open Source | 18 | Intermediate |

### Reporting

| Tool | Purpose | License | Level | Difficulty |
|------|---------|---------|-------|------------|
| Dradis | Collaborative reporting platform | Freemium | all | Intermediate |
| Ghostwriter | Reporting and engagement management | Open Source | all | Advanced |
| Serpico | Pentest report generator | Open Source | all | Intermediate |
| CherryTree | Hierarchical notes for engagements | Open Source | all | Beginner |
| Obsidian | Markdown knowledge base | Free | all | Beginner |
| Markdown | Plain-text reporting format | Open | all | Beginner |

### Practice Labs

| Platform | Purpose | License | Level | Difficulty |
|----------|---------|---------|-------|------------|
| Kali Linux | Primary offensive security OS | Open Source | 0–2 | Beginner |
| Parrot OS | Alternative security OS | Open Source | 0–2 | Beginner |
| Hack The Box | Realistic lab machines and CTFs | Freemium | 5+ | Intermediate |
| TryHackMe | Guided beginner-to-advanced rooms | Freemium | 0+ | Beginner |
| PortSwigger Academy | Free web security labs | Free | 8–9 | Beginner |
| VulnHub | Downloadable vulnerable VMs | Free | 5+ | Intermediate |

### Security Resources

| Resource | Purpose | License | Level | Difficulty |
|----------|---------|---------|-------|------------|
| CyberChef | Data encoding/decoding, analysis "recipes" | Open Source | 4 | Beginner |
| Exploit-DB | Public exploit archive | Free | 10 | Beginner |
| SecLists | Wordlists for fuzzing and brute force | Open Source | 7–9 | Beginner |
| GTFOBins | Unix binary abuse reference | Open Source | 11 | Intermediate |
| LOLBAS | Windows "living off the land" binaries | Open Source | 11, 16 | Intermediate |
| VirusTotal | Multi-engine malware/file reputation | Freemium | 4, 15 | Beginner |

---

## Part 3 — The Free Starter Stack

You can complete this entire book without paying for anything. Install these first:

```
┌────────────────────────────────────────────────────────┐
│  FREE STARTER STACK (Kali Linux)                       │
├────────────────────────────────────────────────────────┤
│  Foundation   Kali Linux · VirtualBox · Parrot OS      │
│  Network      Nmap · Wireshark · tcpdump · Netcat      │
│  Recon        Shodan (free) · theHarvester · Subfinder │
│  Web          Burp Community · ZAP · ffuf · Gobuster   │
│  Exploit      Metasploit · Searchsploit · SQLmap       │
│  Privesc      LinPEAS · WinPEAS                        │
│  Credentials  Hydra · Hashcat · John                   │
│  Wireless     Aircrack-ng · Wifite                     │
│  AD           BloodHound · Impacket                    │
│  Cloud        Trivy · Prowler · Checkov                │
│  Reporting    CherryTree · Obsidian                    │
│  Practice     TryHackMe · PortSwigger Academy          │
│  Resources    CyberChef · SecLists · GTFOBins · LOLBAS │
└────────────────────────────────────────────────────────┘
```

### Commercial Tools and Their Free Alternatives

| Commercial tool | Free alternative | Trade-off |
|-----------------|------------------|-----------|
| Burp Suite Pro | Burp Community / OWASP ZAP | No automated scanner in Community |
| Nessus | OpenVAS (Greenbone) | Slower updates, more setup |
| IDA Pro | Ghidra / IDA Free | Steeper learning curve |
| Binary Ninja | Ghidra / Cutter | Different UI, fewer plugins |
| Maltego XL | Maltego Community / SpiderFoot | Limited transforms |
| Cobalt Strike | Sliver / Metasploit | Different workflows, still capable |

---

## Part 4 — Tool Selection Cheat Sheet

Match the tool to the question you are asking:

| Question | Tool |
|----------|------|
| What hosts are alive? | Nmap, RustScan, naabu |
| What services are running? | Nmap -sV, Masscan |
| What domains/subdomains exist? | Subfinder, Amass, theHarvester |
| What is exposed publicly? | Shodan, Censys |
| What does the web app accept? | Burp Suite, ZAP, ffuf, Arjun |
| What web paths exist? | Gobuster, ffuf, Dirsearch |
| Is this server misconfigured? | Nikto, Nuclei, WPScan |
| Is this host vulnerable? | OpenVAS, Nessus, Nuclei |
| Can I exploit it? | Metasploit, SQLmap, Searchsploit |
| Can I escalate privileges? | LinPEAS, WinPEAS, PowerUp |
| Can I crack this hash? | Hashcat, John |
| Can I spray these credentials? | Hydra, Medusa, Kerbrute |
| What is on the network? | Wireshark, tcpdump, Bettercap |
| How does this AD forest work? | BloodHound, Impacket, NetExec |
| What is this binary doing? | Ghidra, x64dbg, Radare2 |
| What is in this cloud account? | ScoutSuite, Prowler |
| Is this container safe? | Trivy, Dockle, Checkov |
| What do I report? | CherryTree, Obsidian, Dradis |

---

## Part 5 — Safety, Licensing & Ethics

1. **Authorization first.** Written permission before any active testing. Passive OSINT (Shodan, WHOIS) is generally safe; scanning and exploitation are not.
2. **Stay in the lab.** Use the isolated VirtualBox network from Appendix A for every practical exercise.
3. **Respect licenses.** Some tools restrict commercial use in their free tiers. Read the license before using a tool in paid client work.
4. **Document everything.** Log commands, timestamps, and findings — this is what separates a professional from a script kiddie.
5. **Know the law.** In Rwanda, unauthorized access to computer systems is a criminal offence. This book exists to build defenders, not offenders.

---

*Appendix G — Ethical Hacking Tools Reference · Mukamyi Izere Arcange · 2026 Edition*
