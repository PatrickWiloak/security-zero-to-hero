---
last-updated: 2027-01-01
applies-to: SY0-701 (Security+ V7), objectives document version 7.0; last English exam date 2027-06-11
difficulty: beginner
reading-time: 25 min
---

# Still sitting SY0-701 (until 2027-06-11)?

This guide follows **SY0-801**, the current Security+ exam. SY0-701 can still be booked until it retires: **June 11, 2027 in English**, and August 13, 2027 in Japanese, Portuguese, Spanish and Thai. Both exams earn the same Security+ certification.

If you are booked on SY0-701, use notes 01 to 05 and then this page. It lists what differs and teaches the SY0-701 topics that SY0-801 no longer names. If you are sitting SY0-801, skip this page.

Everything here comes from comparing CompTIA's two objectives documents side by side.

For practice, the [Security+ questions on gitGood.dev](https://gitgood.dev/certifications/comptia/security-plus), our practice app, still follow SY0-701 (checked 2027-01-01).

**[📖 CompTIA Security+ V7](https://www.comptia.org/en/certifications/security/v7/)** - SY0-701 details and retirement dates (read 2027-01-01)
**[📖 SY0-701 exam objectives (PDF)](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be)** - objectives document version 7.0
**[📖 SY0-801 exam objectives (PDF)](https://lecbyo.files.cmp.optimizely.com/download/77f3bd3223ac11f180820e495f189928)** - objectives document version 2.0

## Which exam should you take?

| Your situation | Take |
|----------------|------|
| You have already studied SY0-701 and can sit it by early May 2027 | SY0-701. That leaves time for one retake before June 11 |
| You are starting now | SY0-801. It stays current longest |
| You need the exam in Japanese, Portuguese, Spanish or Thai | SY0-701. CompTIA lists SY0-801 in English only (read 2027-01-01) |
| You are halfway through an SY0-701 course | Book a date you can keep before June 11, or switch. Most of what you have learned carries over |

Do not book SY0-701 for the last week. If something goes wrong, there is no second chance on that version.

## What is the same

Maximum 90 questions, 90 minutes, multiple choice and performance-based, 750 to pass on a scale of 100 to 900.

## What moved

| Domain | SY0-701 | SY0-801 |
|--------|--------:|--------:|
| 1. General Security Concepts | 12% | 16% |
| 2. Threats, Vulnerabilities, and Mitigations (701) / Attacks (801) | 22% | 24% |
| 3. Security Architecture | 18% | 19% |
| 4. Security Operations | 28% | 27% |
| 5. Security Program Management and Oversight | 20% | 14% |
| **Number of objectives** | **28** | **27** |

On SY0-701, give governance and risk more time: it is a fifth of the exam.

### Where each SY0-701 objective is taught

| SY0-701 objective | Read |
|-------------------|------|
| 1.1 Security controls, 1.2 Fundamental concepts | [1.1](01-security-concepts.md#11-security-concepts-and-controls), plus physical security and Zero Trust planes below |
| 1.3 Change management | [1.2](01-security-concepts.md#12-change-management-and-its-effect-on-security) |
| 1.4 Cryptographic solutions | [1.3](01-security-concepts.md#13-choosing-the-right-cryptography) |
| 2.1 Threat actors | [2.2](02-threats-vulnerabilities.md#22-threat-actors-and-motivations) |
| 2.2 Vectors and attack surfaces | [2.3](02-threats-vulnerabilities.md#23-threat-vectors-and-sources) |
| 2.3 Types of vulnerabilities | [2.4](02-threats-vulnerabilities.md#24-types-of-vulnerabilities-and-attack-surfaces) |
| 2.4 Indicators | [2.5](02-threats-vulnerabilities.md#25-indicators-of-malicious-activity) |
| 2.5 Mitigation techniques, 4.1 Security techniques, 4.5 Enterprise capabilities | [4.1](04-security-operations.md#41-mitigating-controls) |
| 3.1, 3.2, 3.3, 3.4 | Same numbers in [notes 03](03-security-architecture.md) |
| 4.2 Assets, 4.3 Vulnerability management, 4.4 Alerting | Same numbers in [notes 04](04-security-operations.md) |
| 4.6 Identity and access | [4.5](04-security-operations.md#45-identity-and-access-management) |
| 4.7 Automation | [4.6](04-security-operations.md#46-automation-orchestration-and-ai) |
| 4.8 Incident response | [4.7](04-security-operations.md#47-incident-response) |
| 4.9 Data sources | [4.8](04-security-operations.md#48-data-and-artifacts-for-investigations) |
| 5.1 to 5.6 | Same numbers in [notes 05](05-governance-compliance.md) |

---

## What you can skip for SY0-701

These appear in the SY0-801 objectives and not in the SY0-701 objectives (a few, such as CAPTCHA and WIPS, are only in SY0-701's acronym list). Harmless to know, but not your priority.

- **All of [2.6, AI threats](02-threats-vulnerabilities.md#26-threats-and-vulnerabilities-from-ai)**, large language models as a vulnerability, deepfakes and AI capabilities in operations
- Change advisory board, fail forward
- RCS, CAPTCHA and browser-based vectors, quishing, user enumeration, MFA bypass, canary accounts
- Community cloud, usability, environmental requirements
- Security Service Edge, gMSAs, end-to-end encrypted messaging, out-of-band management
- Data transpose, deidentification, data operator, subprocessor
- IPAM, CSPM, secrets scanning, BIMI, wireless IPS, captive portals
- Passkeys, backup codes, emergency access accounts, compromised credential monitoring
- Negotiation, mandatory reporting, IPFIX, surveillance footage, log-parsing techniques
- RFP, RFI, RFQ, EOI, SLO, vendor registry, vendor lock-in
- AML/CTF, anti-bribery, opt-in and opt-out, data correction, processing restrictions
- ATT&CK, Kill Chain and Diamond Model, sampling, audit charter, behavioral testing
- LMS, one-to-one and one-to-many delivery, personnel behavior risk scoring

---

## What you must add for SY0-701

SY0-701 names the topics below and SY0-801 does not. Learn them if you are sitting SY0-701.

### Domain 1

**Physical security:**

| Control | Purpose |
|---------|---------|
| Bollards | Short posts that stop vehicles |
| Access control vestibule | Two doors, one open at a time; stops tailgating |
| Fencing, lighting | Deter and slow intruders; help cameras see |
| Video surveillance, security guard, access badge | Detect and record; decide and react; identify |
| Infrared sensor | Senses heat |
| Pressure sensor | Senses weight |
| Microwave sensor | Senses movement by radio waves; covers large areas |
| Ultrasonic sensor | Senses movement by sound waves |

**Zero Trust planes.** The *control plane* decides: adaptive identity (access changes with context), threat scope reduction (limit what can be reached), policy-driven access control, the policy engine and the policy administrator. The *data plane* carries traffic: the subject or system, implicit trust zones, and the policy enforcement point. To place a component, ask whether it decides or carries traffic.

**Cryptography:** learn TPM, HSM, key management system and secure enclave ([tools](01-security-concepts.md#tools)), and that steganography, tokenization and data masking are listed as obfuscation. *Key stretching* makes each password guess slow. *Blockchain* links records with hashes so that changing one breaks the rest. An *open public ledger* is a record that anyone can read and check.

### Domain 2

**Different names for the same things:** nation-state (state-sponsored), philosophical or political beliefs (ideological, political), blackmail (extortion), disruption or chaos (fear or chaos), bloatware (unwanted preinstalled software). SY0-701 also lists *shadow IT as a threat actor*, and adds data exfiltration, service disruption and war as motivations.

**Vectors and social engineering:**

| Term | Meaning |
|------|---------|
| Pretexting | An invented story to gain trust |
| Typosquatting | A domain one typing slip away from the real one |
| Brand impersonation | Pretending to be a known company |
| Misinformation / disinformation | False information spread by mistake / on purpose |
| Client-based vs. agentless | Vulnerable software installed on the device / reached without installing anything |
| Default credentials, open service ports | Factory passwords; services left listening |

**Vulnerabilities:** *memory injection* (hostile code placed into a running process), *SQL injection* (commands entered as data) and *cross-site scripting* (hostile script shown to other users), firmware, end-of-life hardware, side loading, VM escape, resource reuse, and supply chain split into service, hardware and software providers.

**Attacks:**

| Term | Meaning |
|------|---------|
| Amplified DDoS | A small request causes a large reply |
| Reflected DDoS | Requests forged with the victim's address, so replies hit the victim |
| Collision attack | Finding two inputs with the same hash |
| Birthday attack | Uses probability to find a collision faster than expected |
| Downgrade attack | Forces weaker encryption |
| RFID cloning | Copies an access card |
| Environmental attack | Interferes with power, cooling or water |

**Indicators:** blocked content, resource inaccessibility, *out-of-cycle logging* (activity at a time it should not happen), *published/documented* (your data appears in public) and missing logs.

**Mitigations (2.5):** segmentation, access control lists and permissions, application allow lists, isolation, patching, encryption, monitoring, least privilege, configuration enforcement, decommissioning, and hardening (endpoint protection, host firewall, HIPS, disabled ports, changed default passwords, removed software).

### Domain 3

| Term | Meaning |
|------|---------|
| Software-defined networking (SDN) | Network control moved from devices into central software |
| Containerization | Applications packaged with their dependencies, sharing the host's kernel; lighter than virtual machines, weaker isolation |
| ICS / SCADA | Industrial control systems, and the systems that supervise them |
| Real-time operating system (RTOS) | Guarantees response within a fixed time; usually little built-in security |
| Embedded system | A computer inside another product; often hard or impossible to patch |
| Centralized vs. decentralized | One point of control and failure / spread out and harder to govern |
| Risk transference, responsiveness, patch availability | Listed as considerations when comparing designs |
| Next-generation firewall (NGFW) | Firewall with application awareness and built-in intrusion prevention |
| Jump server | The single hardened machine administrators go through |
| Proxy server | Makes requests for clients, and can filter and log them |
| Port security, 802.1X, EAP | Limits devices per switch port; authenticates before access; the framework that carries the authentication |
| SD-WAN | Software control over several wide-area links |
| Secure access service edge (SASE) | SD-WAN together with cloud-delivered security |
| Active vs. passive, inline vs. tap | Acts on traffic or only watches; in the path or on a copy |
| Regulated data, trade secret | Protected by law; valuable because it is secret |
| Human-readable and non-human-readable | Plain text versus barcodes or binary |
| Geographic dispersion, continuity of operations | Spread sites far apart; keep essential functions going |
| Journaling, replication | Record each change so it can be replayed; copy data continuously |

### Domain 4

| Term | Meaning |
|------|---------|
| Secure baseline | Establish, deploy and maintain a standard secure configuration |
| Site survey, heat map | Measure wireless coverage; draw it on a floor plan |
| WPA3, RADIUS | Current Wi-Fi security, using SAE instead of the older pre-shared key handshake; central server for authentication, authorization and accounting |
| COPE, CYOD | Company-owned device with some personal use; employee chooses from an approved list |
| Dynamic analysis, package monitoring | Test the running application; watch third-party libraries for known flaws |
| Exposure factor | Share of an asset lost in one event |
| Exceptions and exemptions | Approved permission not to meet a requirement |
| File integrity monitoring | Alerts when important files change |
| DNS filtering, URL scanning, reputation | Ways to block harmful sites |
| User behavior analytics | Learns normal behavior and flags the unusual |
| Attribute-based access control | Decides from attributes such as role, place, time and device together |
| Password vaulting, ephemeral credentials | Privileged passwords checked out of a safe; credentials that expire within minutes |
| Attestation (identity) | Confirming that a claim about a user or device is true |
| Somewhere you are | Location as a factor |
| Workforce multiplier, technical debt | Automation lets a small team do more; shortcuts that cost more later |

SY0-701 lists the incident response process as **preparation, detection, analysis, containment, eradication, recovery, lessons learned**. Use those words and that order.

### Domain 5

| Term | Meaning |
|------|---------|
| Boards, committees, government entities | Types of governance structure, centralized or decentralized |
| Software development lifecycle (SDLC) policy | Security built into each stage of development |
| Ad hoc, recurring, one-time, continuous | When a risk assessment is done |
| Key risk indicator (KRI) | A number that warns a risk is rising |
| Risk tolerance, risk threshold | Acceptable variation; the level where action is required |
| Expansionary, conservative, neutral | Kinds of risk appetite |
| Exemption vs. exception | Permanent or general release from a rule / approved one-time or temporary departure. CompTIA does not define the difference |
| Business partners agreement (BPA) | How partners share responsibility, profit and decisions |
| Work order (WO) | A single task under a wider agreement |
| Due diligence vs. due care | Investigating before acting / acting responsibly afterwards |
| Data subject | The person the data is about |
| Data inventory and retention | Knowing what you hold and how long you keep it |
| Anomalous behavior recognition | Noticing risky, unexpected or unintentional actions |
| Phishing campaigns | Planned simulations, and how to respond to reported messages |

---

## Study plan for SY0-701

Follow the [practice plan](../practice-plan.md) with these changes:

1. Leave out the session on AI threats.
2. Add one session each on the Domain 3 and Domain 4 tables above.
3. Give Domain 5 two extra sessions, because it is worth 20% rather than 14%.
4. Use SY0-701 practice exams for the final check. In our [practice questions](../../../../resources/practice-questions/comptia-security-plus.md), each question shows its SY0-801 objective; skip the ones marked *801 only*.

[Back to the guide](../README.md)
