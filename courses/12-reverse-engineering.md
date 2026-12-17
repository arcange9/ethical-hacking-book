# Course 12 — Reverse Engineering & Malware Analysis

*Designed by Mukamyi Izere Arcange*

---

## Overview

Reverse engineering answers the question "what does this binary actually do?" This course teaches static and dynamic analysis of safe, supplied samples — building the skills used in malware triage, vulnerability research and incident response.

**Duration:** 4 weeks (8 hours/week) · **Level:** Advanced · **Book levels:** 14–15 · **Prerequisites:** Assembly basics, C programming, Course 08

## Learning Outcomes

1. Recognise PE/ELF structure and imports
2. Perform static analysis with Ghidra and Radare2
3. Debug binaries dynamically with x64dbg
4. Triage a suspicious sample safely
5. Write an analysis report with indicators of compromise

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Binary formats | PE, ELF, sections, imports | — |
| 2 | Static analysis | Decompilation, function recovery | Ghidra, Cutter |
| 3 | Disassembly | Instruction-level reading | Radare2, IDA Free |
| 4 | Dynamic analysis | Breakpoints, memory, registers | x64dbg |
| 5 | Malware triage | Behaviour, persistence, IOCs | Ghidra, sandbox |
| 6 | Reporting IOCs | Structure, sharing, defensive use | — |

## Hands-On Labs

1. **Lab 12.1** — Identify imports and suspicious strings in a supplied binary.
2. **Lab 12.2** — Ghidra: recover the main logic of a crackme.
3. **Lab 12.3** — x64dbg: bypass a simple check in a crackme.
4. **Lab 12.4** — Triage a supplied safe sample; list IOCs.
5. **Lab 12.5** — Write a 2-page malware analysis report.

> Analyse only supplied samples in isolated VMs. Never run unknown binaries on a live system.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Static analysis quality | 30% |
| Dynamic analysis | 30% |
| IOC accuracy | 25% |
| Safety & reporting | 15% |

## Resources

- Book Levels 14–15
- Appendix G — Reverse Engineering table
- Malware analysis labs (Flare-On archives)
