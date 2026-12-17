# Course 14 — Containers & DevSecOps

*Designed by Mukamyi Izere Arcange*

---

## Overview

Modern delivery pipelines need security built in, not bolted on. This course teaches container scanning, infrastructure-as-code checks and CI security gates — the practical side of DevSecOps.

**Duration:** 3 weeks (6 hours/week) · **Level:** Advanced · **Book level:** 18 · **Prerequisites:** Linux, Git, basic Docker

## Learning Outcomes

1. Scan images and filesystems for vulnerabilities
2. Audit Dockerfiles and container configs
3. Check infrastructure-as-code before deployment
4. Add security gates to CI pipelines
5. Benchmark Kubernetes and Docker hosts

## Modules

| Module | Title | Focus | Tools |
|--------|-------|-------|-------|
| 1 | DevSecOps principles | Shift-left, gates, ownership | — |
| 2 | Image scanning | CVEs, secrets, SBOM | Trivy |
| 3 | Dockerfile hygiene | Best practices, linting | Dockle, Docker Bench |
| 4 | IaC scanning | Terraform/CloudFormation checks | Checkov |
| 5 | Kubernetes benchmarks | CIS controls | kube-bench, kube-hunter |
| 6 | CI integration | Gates, failure policy, reporting | GitHub Actions |

## Hands-On Labs

1. **Lab 14.1** — Trivy scan a deliberately vulnerable image.
2. **Lab 14.2** — Dockle: fix 5 Dockerfile issues.
3. **Lab 14.3** — Checkov on a sample Terraform repo.
4. **Lab 14.4** — Add a Trivy gate to a GitHub Actions workflow.
5. **Lab 14.5** — kube-bench on minikube; interpret failures.

## Assessment

| Criterion | Weight |
|-----------|--------|
| Scanning accuracy | 30% |
| Remediation quality | 40% |
| CI integration | 30% |

## Resources

- Book Level 18
- Appendix G — Containers & DevSecOps table
