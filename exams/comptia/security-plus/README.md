# CompTIA Security+ (SY0-801)

> **This guide follows SY0-801 (Security+ V8), launched November 17, 2026.** SY0-701 (V7) can still be taken until June 11, 2027 in English, and August 13, 2027 in Japanese, Portuguese, Spanish and Thai. Both earn the same certification. **Booked on SY0-701?** Read [Still sitting SY0-701?](notes/06-sy0-801-changes.md) first.

Security+ is the usual first security certification, and the one that entry-level job ads name most. It covers a lot of ground without going deep: you need to recognize the right idea in a situation, not configure a product.

## Exam Overview

- **Exam Code:** SY0-801 (V8)
- **Launched:** November 17, 2026
- **Duration:** 90 minutes
- **Number of Questions:** Maximum of 90, multiple choice and performance-based
- **Passing Score:** 750 on a scale of 100 to 900
- **Cost:** $439 USD, or $579 USD with one retake (CompTIA US voucher page, read 2027-01-01; other countries differ)
- **Language:** English
- **Delivery:** Pearson VUE, at a test center or online
- **Validity:** 3 years, renewable through CompTIA's continuing education program
- **Prerequisites:** None. CompTIA recommends two years of hands-on experience as a security administrator
- **Retirement:** CompTIA estimates three years after launch

**[📖 CompTIA Security+ V8](https://www.comptia.org/en/certifications/security/v8/)** - exam details, read 2027-01-01
**[📖 SY0-801 exam objectives (PDF)](https://lecbyo.files.cmp.optimizely.com/download/77f3bd3223ac11f180820e495f189928)** - objectives document version 2.0, the source for this whole guide
**[📖 CompTIA exam vouchers](https://www.comptia.org/en-us/certifications/exam-vouchers/)** - current prices

### What CompTIA does not publish

The number of performance-based questions, how much each question is worth, which questions offer partial credit, and the pass rate. Any site that states these as fact is guessing. Domain weights are published; weights for single objectives are not. CompTIA also says its lists of examples are not complete, so a question may use a term that is not listed.

## Exam Domains

| Domain | Weight | Objectives | Notes |
|--------|-------:|-----------:|-------|
| 1. General Security Concepts | 16% | 3 | [Notes 01](notes/01-security-concepts.md) |
| 2. Threats, Vulnerabilities, and Attacks | 24% | 6 | [Notes 02](notes/02-threats-vulnerabilities.md) |
| 3. Security Architecture | 19% | 4 | [Notes 03](notes/03-security-architecture.md) |
| 4. Security Operations | 27% | 8 | [Notes 04](notes/04-security-operations.md) |
| 5. Security Program Management and Oversight | 14% | 6 | [Notes 05](notes/05-governance-compliance.md) |

Domains 2 and 4 together are 51% of the exam.

## Where to start: easy points first

Do not read straight through. Collect the quick marks first, because they build vocabulary and confidence, then spend your real effort on the scenario objectives.

1. **Quick marks (week 1):** control types (1.1), change management (1.2), threat actors (2.2), policy or standard or procedure (5.1), risk formula (5.2), awareness (5.6), and RTO and RPO (3.4).
2. **Vocabulary with many neighbors (weeks 2 and 3):** cryptography (1.3), AI threats (2.6), vectors (2.3), vulnerabilities (2.4), data roles and methods (3.3), vendor agreements (5.3).
3. **Scenarios (weeks 4 and 5):** indicators (2.5), mitigating controls (4.1), identity (4.5), incident response (4.7), investigation data (4.8).

**Skim:** cipher internals, RAID arithmetic, product names, the text of laws, control numbers in frameworks. **Skip:** long port lists. The objectives contain none, and the [short table](notes/03-security-architecture.md#insecure-protocols-and-what-replaces-them) is enough.

## Objective coverage

Every SY0-801 objective and the section that teaches it: 27 of 27. *Scenario* marks objectives that begin "Given a scenario".

| Objective | Topic | Scenario | Section |
|-----------|-------|:--------:|---------|
| 1.1 | Security concepts and controls | | [Notes 01](notes/01-security-concepts.md#11-security-concepts-and-controls) |
| 1.2 | Impact of change management | Yes | [Notes 01](notes/01-security-concepts.md#12-change-management-and-its-effect-on-security) |
| 1.3 | Appropriate cryptographic solutions | | [Notes 01](notes/01-security-concepts.md#13-choosing-the-right-cryptography) |
| 2.1 | Characteristics of threats and vulnerabilities | | [Notes 02](notes/02-threats-vulnerabilities.md#21-threats-and-vulnerabilities) |
| 2.2 | Threat actors and motivations | | [Notes 02](notes/02-threats-vulnerabilities.md#22-threat-actors-and-motivations) |
| 2.3 | Threat vectors and sources | | [Notes 02](notes/02-threats-vulnerabilities.md#23-threat-vectors-and-sources) |
| 2.4 | Vulnerabilities and attack surfaces | | [Notes 02](notes/02-threats-vulnerabilities.md#24-types-of-vulnerabilities-and-attack-surfaces) |
| 2.5 | Indicators of malicious activity | Yes | [Notes 02](notes/02-threats-vulnerabilities.md#25-indicators-of-malicious-activity) |
| 2.6 | Threats and vulnerabilities from AI | | [Notes 02](notes/02-threats-vulnerabilities.md#26-threats-and-vulnerabilities-from-ai) |
| 3.1 | Architecture models | | [Notes 03](notes/03-security-architecture.md#31-architecture-models-and-their-trade-offs) |
| 3.2 | Managing the architecture | Yes | [Notes 03](notes/03-security-architecture.md#32-managing-the-security-architecture) |
| 3.3 | Protecting data | | [Notes 03](notes/03-security-architecture.md#33-protecting-data) |
| 3.4 | Resilience and recovery | | [Notes 03](notes/03-security-architecture.md#34-resilience-and-recovery) |
| 4.1 | Mitigating controls | Yes | [Notes 04](notes/04-security-operations.md#41-mitigating-controls) |
| 4.2 | Asset management | | [Notes 04](notes/04-security-operations.md#42-asset-management) |
| 4.3 | Vulnerability management | Yes | [Notes 04](notes/04-security-operations.md#43-vulnerability-management) |
| 4.4 | Alerting and monitoring | | [Notes 04](notes/04-security-operations.md#44-alerting-and-monitoring) |
| 4.5 | Identity and access management | Yes | [Notes 04](notes/04-security-operations.md#45-identity-and-access-management) |
| 4.6 | Automation, orchestration and AI | Yes | [Notes 04](notes/04-security-operations.md#46-automation-orchestration-and-ai) |
| 4.7 | Incident response | | [Notes 04](notes/04-security-operations.md#47-incident-response) |
| 4.8 | Data and artifacts for investigations | Yes | [Notes 04](notes/04-security-operations.md#48-data-and-artifacts-for-investigations) |
| 5.1 | Governance, risk and compliance artifacts | | [Notes 05](notes/05-governance-compliance.md#51-governance-risk-and-compliance-artifacts) |
| 5.2 | Risk management | | [Notes 05](notes/05-governance-compliance.md#52-risk-management) |
| 5.3 | Third-party risk | | [Notes 05](notes/05-governance-compliance.md#53-third-party-risk) |
| 5.4 | Compliance | | [Notes 05](notes/05-governance-compliance.md#54-compliance) |
| 5.5 | Audit and assessment | | [Notes 05](notes/05-governance-compliance.md#55-audit-and-assessment) |
| 5.6 | Security awareness | Yes | [Notes 05](notes/05-governance-compliance.md#56-security-awareness) |

Nine of the 27 are scenario objectives. They are where performance-based questions fit most naturally, though CompTIA does not say which objectives those come from.

## Study Materials

- [Fact sheet](fact-sheet.md) - the whole exam on a few pages, for the last week
- [Practice plan](practice-plan.md) - six weeks, about an hour and a half a day
- [Scenarios](scenarios.md) - worked situations, including performance-based style tasks
- [Strategy](strategy.md) - how to read questions and use your 90 minutes
- [Practice questions](../../../resources/practice-questions/comptia-security-plus.md) - 46 original questions with every choice explained
- [Flashcards (CSV)](flashcards.csv) - import into Anki or similar
- [Still sitting SY0-701?](notes/06-sy0-801-changes.md) - what differs, until June 11, 2027

**Hands-on practice:** [harden a Linux server](../../../resources/hands-on-projects/harden-a-linux-server.md), [least-privilege IAM review](../../../resources/hands-on-projects/least-privilege-iam-review.md), [centralized logging and alerting](../../../resources/hands-on-projects/centralized-logging-and-alerting.md)

## Choosing other material

Check that a course, book or practice test says **SY0-801**. SY0-701 material teaches most of the same ideas but has nothing on AI threats and little on several newer topics, and its governance share is too large. Newer editions appear over time, so check the publisher's page before you buy. Avoid "real exam questions": using them breaks CompTIA's candidate agreement and can cost you the certification.

## After Security+

- [CySA+](../cysa-plus/) - the next step for defensive work in a security operations center
- [SecurityX](../securityx/) - CompTIA's advanced exam, for experienced engineers and architects
- [ISC2 SSCP](../../isc2/sscp/) - similar ground, from ISC2
- [Certification roadmap for SOC analysts](../../../resources/certification-roadmap-soc-analyst.md) - how the pieces fit a career
