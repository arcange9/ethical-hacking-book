# Course 11 — Cloud Security

*Designed by Mukamyi Izere Arcange*

---

## Overview

Cloud misconfiguration is now one of the leading causes of breaches. This course teaches cloud assessment from the defender's side: understanding shared responsibility, auditing configurations, and finding exposed resources — using free tools and your own cloud accounts.

**Duration:** 3 weeks (6 hours/week) · **Level:** Advanced · **Book level:** 18 · **Prerequisites:** Linux, basic cloud concepts

## Learning Outcomes

1. Explain the shared responsibility model
2. Audit AWS/Azure/GCP configurations for common weaknesses
3. Find publicly exposed storage and over-permissive IAM
4. Assess Kubernetes clusters with kube-bench and kube-hunter
5. Build a cloud hardening checklist

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | Cloud fundamentals | IAM, VPC, storage, logging | — |
| 2 | Multi-cloud auditing | Posture checks, findings review | ScoutSuite |
| 3 | AWS assessment | IAM, S3, CloudTrail gaps | Prowler |
| 4 | Offensive cloud (lab) | Attack simulation in your own account | Pacu |
| 5 | Container & image scanning | Vulnerabilities, secrets in images | Trivy |
| 6 | Kubernetes assessment | Benchmarks, attack surface | kube-bench, kube-hunter |
| 7 | Hardening & reporting | Controls, prioritisation | — |

## Hands-On Labs

1. **Lab 11.1** — ScoutSuite against your own free-tier account.
2. **Lab 11.2** — Prowler: run and triage 20 findings.
3. **Lab 11.3** — Find and fix an exposed storage bucket in your account.
4. **Lab 11.4** — kube-bench on a local kind/minikube cluster.
5. **Lab 11.5** — Produce a cloud hardening checklist.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Audit accuracy | 35% |
| Remediation quality | 35% |
| Reporting | 30% |

## Resources

- Book Level 18 — Advanced
- Appendix G — Cloud Security table
- CIS Benchmarks (free PDFs)
