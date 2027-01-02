---
last-updated: 2027-01-01
exam-version: SY0-801
---

# CompTIA Security+ (SY0-801) Fact Sheet

> SY0-801 (V8) is the current exam. SY0-701 retires June 11, 2027 in English and August 13, 2027 in other languages; see [Still sitting SY0-701?](notes/06-sy0-801-changes.md)

## Quick Reference

**Exam Code:** SY0-801
**Duration:** 90 minutes
**Questions:** Up to 90 (MCQ + performance-based)
**Passing Score:** 750/900
**Cost:** $439 USD
**Languages:** English
**Validity:** 3 years
**Delivery:** Pearson VUE (testing center or online proctored)

Price from CompTIA's US voucher page, read 2027-01-01. The score scale starts at 100, so 750 is not "83%", and CompTIA does not publish how answers convert to points.

**[📖 CompTIA Security+ V8](https://www.comptia.org/en/certifications/security/v8/)** - exam details
**[📖 SY0-801 exam objectives (PDF)](https://lecbyo.files.cmp.optimizely.com/download/77f3bd3223ac11f180820e495f189928)** - version 2.0

## Domains

| Domain | Weight | About how many of 90 |
|--------|-------:|---------------------:|
| 1. General Security Concepts | 16% | 14 |
| 2. Threats, Vulnerabilities, and Attacks | 24% | 22 |
| 3. Security Architecture | 19% | 17 |
| 4. Security Operations | 27% | 24 |
| 5. Security Program Management and Oversight | 14% | 13 |

The last column is our arithmetic, to help you plan. It is not a CompTIA figure.

---

## Domain 1

**CIA:** confidentiality (no unauthorized reading), integrity (no unauthorized change), availability (there when needed).
**AAA:** authentication (who), authorization (what allowed), accounting (what done).

| Control category | Implemented by |
|------------------|----------------|
| Technical / logical | Technology |
| Managerial / administrative | Management decisions and documents |
| Physical / environmental | Locks, guards, cooling |
| Operational | People, day to day |

| Control type | Does |
|--------------|------|
| Preventive | Stops |
| Deterring | Discourages |
| Detective | Notices |
| Corrective | Repairs |
| Compensating | Substitutes |
| Directive | Instructs |

**Change management:** owner, stakeholders, impact analysis, test results, backout plan, CAB approval, maintenance window, documentation. *Backout* returns to the old state. *Fail forward* fixes with another change, when going back is impossible or worse.

| Need | Use |
|------|-----|
| Keep bulk data secret | AES (symmetric) |
| Agree a key over an open network | Ephemeral Diffie-Hellman |
| Detect change | SHA-256 |
| Prove sender and detect change | Digital signature (signer's *private* key) |
| Send a secret to Sam | Sam's *public* key |
| Store passwords | Salt plus slow hash (Argon2, bcrypt, PBKDF2) |
| Check whether a certificate is revoked | CRL or OCSP |
| Keys for one machine / for many systems | TPM / HSM |

**Broken or banned:** MD5, SHA-1, 3DES for new data, all SSL, TLS 1.0 and 1.1.

---

## Domain 2

**CVE** is the name, **CVSS** the score. Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10.0. Prioritize by severity *plus* exploited now, reachable, and important.

| Clue | Actor |
|------|-------|
| Patient, custom tools, secrets | State-sponsored |
| Money, ransom | Organized crime |
| A cause, defacement | Hacktivist |
| Designs or price lists | Competitor |
| Valid login, grudge | Insider |
| Honest mistake | Accidental |
| Borrowed tools, noisy | Unskilled |

| Clue | Attack |
|------|--------|
| Spreads by itself | Worm |
| Triggered by a date or event | Logic bomb |
| No file on disk | Fileless malware |
| Tools on the machine say clean, outside tools disagree | Rootkit |
| Many accounts, few passwords | Password spraying |
| One account, many passwords | Brute force |
| Error messages reveal valid usernames | User enumeration |
| Repeated push prompts | MFA bypass |
| `../` in a request | Directory traversal |
| `' OR 1=1` | Injection |
| Right name, wrong site, DNS at fault | Cache poisoning |
| Text / voice / QR code | Smishing / vishing / quishing |
| Trusted website infects its visitors | Watering hole |
| Two distant sign-ins, minutes apart | Impossible travel |

| AI clue | Term |
|---------|------|
| Hidden instructions in content | Prompt injection |
| Talked out of its safety rules | Jailbreaking |
| Training data corrupted | Poisoning |
| Input crafted to be misjudged | Evasion |
| Confident but false | Hallucination |
| Cannot say why | Explainability |
| Unfair to a group | Bias |
| Staff paste secrets into it | Data loss |

---

## Domain 3

**Always the customer's job in the cloud:** data and access.

| | Meaning |
|---|---------|
| **RTO** | Longest time down |
| **RPO** | Most data lost, in time. Fix by copying more often |
| **MTTR** | Average time to repair |
| **MTBF** | Average time between failures |

| Site | Ready | Cost |
|------|-------|------|
| Hot | Running, current data | High |
| Warm | Equipment, no current data | Medium |
| Cold | Space and power | Low |

**Backups:** full; *differential* = since last full; *incremental* = since last backup of any kind. Immutable copies beat ransomware. RAID is not a backup. Test by restoring.
**Power:** surge protector (spikes), UPS (minutes), generator (hours), redundant power supply (failed unit).
**Roles:** owner decides, custodian implements, steward keeps quality, controller decides why, processor acts for the controller, subprocessor acts for the processor.
**Methods:** tokenization = vault, masking = partly hidden, hashing = one way, encryption = key.
**Failure:** fail-open favors availability, fail-closed favors security. Human safety beats both.
**SSE:** secure web gateway + CASB + Zero Trust network access. **gMSA:** Windows manages the service password.

| Insecure | Secure |
|----------|--------|
| HTTP 80 | HTTPS 443 |
| Telnet 23 | SSH 22 |
| FTP 21 | SFTP 22 |
| LDAP 389 | LDAPS 636 |
| SNMP v1/v2c | SNMPv3 (161, traps 162) |
| syslog 514 UDP | syslog over TLS 6514 TCP |

---

## Domain 4

| Need | Control |
|------|---------|
| Detect and isolate on a laptop | EDR |
| Join signals across email, identity, endpoints | XDR |
| Authenticate before the network port works | 802.1X |
| Only healthy devices join | Posture check (NAC) |
| Stop SQL injection at the edge | WAF |
| Block in the traffic path / only alert | IPS / IDS |
| Find fake access points | WIPS |
| Alert on any use of a dummy account | Canary account |
| Stop card numbers leaving by email | DLP |
| Find public cloud storage | CSPM |
| Find unknown addresses in use | IPAM |
| Find keys in code | Secrets scanning |

**Email:** SPF (allowed servers), DKIM (signature), DMARC (alignment, policy, reports), BIMI (logo, needs DMARC enforcement).
**Cookies:** `HttpOnly` (scripts), `Secure` (sniffing), `SameSite` (cross-site requests).
**Assets:** plan, acquire, assign, monitor, dispose. **Media:** clear, purge, destroy. Degaussing does nothing to SSDs.
**Vulnerabilities:** identify, prioritize, remediate, *verify by rescanning*, report.
**SIEM** notices, **SOAR** acts. **NetFlow/IPFIX** = who and how much; **packet capture** = content. Syslog 0 is the most severe.
**Access:** role-based (job), rule-based (everyone), mandatory (labels), discretionary (owner), time-based, just-in-time.
**SAML** = enterprise sign-in assertions, **LDAP** = directory, **OAuth** = delegated access.
**Passwords, NIST 800-63B-4:** 15 or more characters alone, 8 or more with MFA, no forced mixtures, no routine expiry, block leaked ones.
**Automation:** more harm or harder to undo = more human approval.
**Incident response:** preparation, identification, investigation, containment, (negotiation), eradication and recovery, notification, post-incident.
**Volatility:** registers and cache, RAM, temp and swap, disk, remote logs, archives.

---

## Domain 5

| Document | Is |
|----------|-----|
| Policy | Mandatory intent |
| Standard | Mandatory, measurable |
| Procedure | Steps |
| Guideline | Advice |

**ALE = SLE x ARO.** Once in 5 years is an ARO of 0.2.
**Treatment:** mitigate, transfer, accept, avoid. *Residual* risk is what remains. *Appetite* is what you are willing to take.
**BIA** comes before the recovery plan and sets RTO and RPO.

| Agreement | Clue |
|-----------|------|
| SLA / SLO | Contract / the number in it |
| MOU / MOA | Intent / specific duties |
| NDA | Secrecy |
| MSA / SOW | General terms / one project |
| RFI / RFP / RFQ / EOI | Information / solution / price / interest |

**Legal hold** stops automatic deletion. **Attestation** = a formal declaration; **acknowledgement** = "I have read it".
**Tests:** known, partially known, unknown environment. Passive reconnaissance makes no contact; active does.
**Models:** ATT&CK (techniques), Kill Chain (seven stages), Diamond (adversary, capability, infrastructure, victim).
**Training:** initial, ongoing, targeted (group), corrective (after a mistake). Report rate beats completion rate.

---

## Acronyms worth a last look

CompTIA's objectives end with its own acronym list. These are the ones people most often forget.

| Acronym | Meaning |
|---------|---------|
| AML/CTF | Anti-money laundering / counter-terrorism financing |
| ARO, SLE, ALE | Annualized rate of occurrence, single loss expectancy, annualized loss expectancy |
| BIMI | Brand Indicators for Message Identification |
| CAB | Change advisory board |
| CRL, OCSP, CSR | Certificate revocation list, Online Certificate Status Protocol, certificate signing request |
| CSPM | Cloud security posture management |
| CWE | Common Weakness Enumeration |
| EOI, RFI, RFP, RFQ | Expression of interest, request for information, proposal, quote |
| GBIC, SFP | Gigabit interface converter, small form-factor pluggable (network modules) |
| gMSA | Group Managed Service Account |
| IPAM | IP address management |
| IPFIX | IP Flow Information Export |
| LMS | Learning management system |
| NVD | National Vulnerability Database |
| PIR | Post-incident reporting |
| RCS | Rich Communication Services |
| RPS | Redundant power supply |
| SCAP | Security Content Automation Protocol |
| SSE | Security Service Edge |
| TOC, TOU | Time-of-check, time-of-use |
| UTM | Unified threat management |
| WIPS | Wireless intrusion prevention system |
| XDR | Extended detection and response |
