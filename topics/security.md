---
last-updated: 2026-10-22
difficulty: any
reading-time: 5 min
---

# Security

Cloud security across pillars: shared responsibility, zero trust, secrets, threat detection, compliance, and the certs that test it. Security is the topic with the highest stakes per character of code.

```mermaid
flowchart TB
  IDENTITY[Identity:<br/>users, roles, federation, MFA, PIM]
  NETWORK[Network:<br/>VPC, security groups, firewalls, WAF, zero trust]
  DATA[Data:<br/>encryption at rest / in transit / in use, KMS, DLP]
  OPS[Detection + response:<br/>GuardDuty / Defender / SCC, SIEM, IR]
  GOV[Governance:<br/>SCPs / Org policies, compliance frameworks, audit]
  IDENTITY --> SCC[Security posture<br/>+ findings]
  NETWORK --> SCC
  DATA --> SCC
  OPS --> SCC
  GOV --> SCC
```

---

## Learn

**Foundations**
- [Shared responsibility model](../learn/concepts/shared-responsibility-model.md) - who secures what, per service tier
- [Threat modeling explained](../learn/concepts/threat-modeling-explained.md) - STRIDE and data flow diagrams
- [Phishing and social engineering](../learn/concepts/phishing-and-social-engineering.md) - the defender's view of the most common attack
- [Security awareness training](../learn/concepts/security-awareness-training.md) - changing behaviour, measuring reporting not clicks, and why blame backfires
- [Risk management basics](../learn/concepts/risk-management-basics.md) - registers, appetite, ALE and the four risk responses
- [Privacy engineering basics](../learn/concepts/privacy-engineering-basics.md) - data minimisation, PII inventory and DSAR handling

**Identity and access**
- [IAM explained](../learn/concepts/iam-explained.md) - the foundation of authorization
- [MFA and passkeys](../learn/concepts/mfa-and-passkeys.md) - phishing-resistant authentication
- [OAuth and OIDC explained](../learn/concepts/oauth-and-oidc-explained.md) - delegated access and federated login
- [Least privilege explained](../learn/concepts/least-privilege-explained.md) - limiting blast radius
- [Zero trust explained](../learn/concepts/zero-trust-explained.md) - no implicit trust from network location

**Data protection**
- [Encryption explained](../learn/concepts/encryption-explained.md) - at rest, in transit, envelope encryption and KMS
- [TLS and HTTPS](../learn/concepts/tls-and-https.md) - encryption in transit
- [Hashing and password storage](../learn/concepts/hashing-and-password-storage.md) - salts and slow hashes
- [Secrets management](../learn/concepts/secrets-management.md) - credentials out of code and config
- [Data loss prevention explained](../learn/concepts/data-loss-prevention-explained.md) - classification, discovery and DLP policies
- [Backup and ransomware resilience](../learn/concepts/backup-and-ransomware-resilience.md) - 3-2-1-1-0, immutability, restore testing

**Network, application and supply chain**
- [Network security basics](../learn/concepts/network-security-basics.md) - firewalls, segmentation, security groups vs NACLs, WAF
- [DNSSEC explained](../learn/concepts/dnssec-explained.md) - signed zones, the chain of trust, and how a broken DS record takes a domain offline
- [OWASP Top 10 explained](../learn/concepts/owasp-top-10-explained.md) - web application risks and their defences
- [Software supply chain security](../learn/concepts/software-supply-chain-security.md) - SBOMs, signing, SLSA, dependency risk
- [OWASP API Security Top 10 explained](../learn/concepts/owasp-api-security-top-10-explained.md) - the ten API-specific risks and their defences
- [Secure SDLC and DevSecOps](../learn/concepts/secure-sdlc-and-devsecops.md) - SAST, DAST, SCA and secret scanning, and where each runs in CI
- [Security headers and CSP](../learn/concepts/security-headers-and-csp.md) - what each header protects and a report-only CSP rollout
- [Email security: SPF, DKIM and DMARC](../learn/concepts/email-security-spf-dkim-dmarc.md) - domain spoofing protection, alignment and the path to p=reject

**Cloud and containers**
- [CSPM and CNAPP explained](../learn/concepts/cspm-and-cnapp-explained.md) - posture management, CWPP, CIEM and attack paths
- [Container security basics](../learn/concepts/container-security-basics.md) - minimal images, scanning, signing, runtime settings
- [Kubernetes security basics](../learn/concepts/kubernetes-security-basics.md) - RBAC, Pod Security Standards, admission control, network policies

**Detection and response**
- [Logging and detection](../learn/concepts/logging-and-detection.md) - what to log, SIEM, detection engineering
- [Incident response basics](../learn/concepts/incident-response-basics.md) - the NIST lifecycle, runbooks, postmortems
- [Vulnerability management](../learn/concepts/vulnerability-management.md) - CVE, CVSS, EPSS, KEV and patch SLAs
- [Endpoint security: EDR and XDR](../learn/concepts/endpoint-security-edr-xdr.md) - behavioural detection, isolation and cross-source incidents
- [MITRE ATT&CK for defenders](../learn/concepts/mitre-attack-for-defenders.md) - reading the matrix and measuring detection coverage
- [Digital forensics basics](../learn/concepts/digital-forensics-basics.md) - evidence handling, chain of custody, volatile-first order
- [Threat intelligence basics](../learn/concepts/threat-intelligence-basics.md) - IOCs vs TTPs, sources, TLP and SOC use
- [Incident response playbooks](../resources/playbooks/) - leaked key, phishing, OAuth grant, ransomware, lost laptop, public bucket

**AI**
- [Guardrails and safety](https://ai.noblerworks.com/learn/concepts/guardrails-and-safety/) - GenAI-specific, but the principles generalize

---

## Compare

- [Security tools](../resources/service-comparison-security-tools.md) - GuardDuty vs Defender vs SCC, secrets managers, WAFs
- [Identity and IAM services](../resources/service-comparison-identity-iam.md)

---

## Reference

- [Architecture pattern: Zero Trust](../resources/architecture-patterns/zero-trust-architecture.md)
- [Architecture pattern: Centralized security logging and SIEM](../resources/architecture-patterns/centralized-security-logging-siem.md)
- [Architecture pattern: Zero trust access for internal apps](../resources/architecture-patterns/zero-trust-access-internal-apps.md)
- [Architecture pattern: Secrets and PKI platform](../resources/architecture-patterns/secrets-and-pki-platform.md)
- [Architecture pattern: SOC detection and response pipeline](../resources/architecture-patterns/soc-detection-and-response-pipeline.md)
- [Case study: Capital One 2019](../resources/case-study-capital-one-2019.md) - SSRF plus an over-permissioned IAM role
- [Case study: SolarWinds 2020](../resources/case-study-solarwinds-2020.md) - build-system supply chain compromise
- [Case study: Log4Shell 2021](../resources/case-study-log4shell-2021.md) - responding to a critical dependency vulnerability
- [Case study: MOVEit 2023](../resources/case-study-moveit-2023.md) - mass exploitation of a file transfer product
- [Case study: Snowflake customer breaches 2024](../resources/case-study-snowflake-customer-breaches-2024.md) - stolen passwords, no MFA, and SaaS shared responsibility
- [Case study: Change Healthcare 2024](../resources/case-study-change-healthcare-2024.md) - ransomware via a remote portal without MFA, and sector concentration
- [Case study: MGM Resorts 2023](../resources/case-study-mgm-resorts-2023.md) - help desk impersonation risk and the cost of shutting down
- [Case study: Colonial Pipeline 2021](../resources/case-study-colonial-pipeline-2021.md) - a legacy VPN account and an IT-to-OT shutdown
- [Compliance: SOC 2](../resources/compliance-guides/soc2.md)
- [Compliance: ISO 27001](../resources/compliance-guides/iso-27001.md)
- [Compliance: NIST CSF 2.0](../resources/compliance-guides/nist-csf.md)
- [Compliance: HIPAA](../resources/compliance-guides/hipaa.md)
- [Compliance: PCI DSS](../resources/compliance-guides/pci-dss.md)
- [Compliance: GDPR](../resources/compliance-guides/gdpr.md)
- [Compliance: FedRAMP](../resources/compliance-guides/fedramp.md)
- [Compliance: NIS2](../resources/compliance-guides/nis2.md)
- [Compliance: DORA](../resources/compliance-guides/dora.md)
- [Compliance: CMMC](../resources/compliance-guides/cmmc.md)
- [Compliance: SOX ITGC](../resources/compliance-guides/sox-itgc.md)
- [Compliance: US state privacy laws](../resources/compliance-guides/us-state-privacy-laws.md)
- [Compliance: CIS Controls v8](../resources/compliance-guides/cis-controls-v8.md)
- [Compliance: NIST SP 800-53](../resources/compliance-guides/nist-sp-800-53.md)
- [Compliance: EU Cyber Resilience Act](../resources/compliance-guides/eu-cyber-resilience-act.md)
- [Compliance: SEC cyber disclosure](../resources/compliance-guides/sec-cyber-disclosure-rule.md)

---

## Build

- [Implement zero trust](../resources/hands-on-projects/implement-zero-trust.md) - identity-aware proxy, MFA, least privilege end-to-end
- [Centralized logging and alerting](../resources/hands-on-projects/centralized-logging-and-alerting.md) - cloud audit logs into a locked archive and tested alerts
- [Harden a Linux server](../resources/hands-on-projects/harden-a-linux-server.md) - SSH, firewall, patching, auditd, measured with Lynis

---

## Certify

**Foundational**
- [Microsoft Security, Compliance, and Identity (SC-900)](../exams/azure/sc-900/)
- [CompTIA Security+](../exams/comptia/security-plus/)

**Cloud security specialties**
- [AWS Security Specialty (SCS-C03)](../exams/aws/specialty/security-scs-c03/)
- [Azure Security Engineer (AZ-500)](../exams/azure/az-500/)
- [Microsoft Security Operations Analyst (SC-200)](../exams/azure/sc-200/)
- [GCP Cloud Security Engineer](../exams/gcp/cloud-security-engineer/)
- [IBM Cloud Security Engineer](../exams/ibm/cloud-security-engineer/)

**Vendor-neutral**
- [CCSK v5 (Cloud Security Alliance)](../exams/cloud-security-alliance/ccsk/)
- [CISSP (ISC2)](../exams/isc2/cissp/) - 8-domain capstone, the gold standard
- [CCSP (ISC2)](../exams/isc2/ccsp/) - cloud-focused
- [CompTIA CySA+](../exams/comptia/cysa-plus/)
- [ISACA CISA](../exams/isaca/cisa/) - audit
- [ISACA CISM](../exams/isaca/cism/) - management

**Kubernetes security**
- [CKS - Certified Kubernetes Security Specialist](../exams/kubernetes/cks/)
- [KCSA - Kubernetes and Cloud Native Security Associate](../exams/kubernetes/kcsa/)

**Network and offensive**
- [Cisco CCNA](https://cloud.noblerworks.com/exams/cisco/ccna-200-301/) - covers basic security
- [Palo Alto PCNSA](../exams/palo-alto-networks/pcnsa/) - firewalls
- [Offensive Security OSCP (PEN-200)](../exams/offensive-security/oscp-pen-200/) - hands-on pentest
- [GitHub Advanced Security](../exams/github/advanced-security/) - SAST/secrets/dependency scanning

**HashiCorp**
- [Vault Associate](../exams/hashicorp/vault-associate/) - secrets management
- [Boundary Associate](../exams/hashicorp/boundary-associate/) - identity-aware access

---

## Roadmap

The career-track view lives in **[Security Engineer roadmap](../resources/certification-roadmap-security-engineer.md)**. Other tracks: [SOC analyst](../resources/certification-roadmap-soc-analyst.md), [GRC analyst](../resources/certification-roadmap-grc-analyst.md), [AppSec engineer](../resources/certification-roadmap-appsec-engineer.md), [cloud security engineer](../resources/certification-roadmap-cloud-security-engineer.md).
