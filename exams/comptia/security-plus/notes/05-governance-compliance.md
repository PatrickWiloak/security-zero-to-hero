---
last-updated: 2027-01-01
applies-to: SY0-801 (Security+ V8), objectives document version 2.0
difficulty: beginner
reading-time: 40 min
---

# Domain 5: Security Program Management and Oversight (14%)

Down from 20% in SY0-701, and still six objectives. That makes it light per topic: mostly vocabulary, one easy formula, and two or three look-alike groups to separate. People with technical jobs tend to neglect it and lose simple marks.

| Order | Objective | Effort | Advice |
|-------|-----------|--------|--------|
| 1 | 5.6 Security awareness | Low | Common sense plus four training types |
| 2 | 5.1 Governance artifacts | Low | Policy, standard, procedure, guideline. Nail this |
| 3 | 5.2 Risk management | Medium | The formula is a gift. Practice it three times |
| 4 | 5.3 Third-party risk | Medium | Agreement types are a matching exercise |
| 5 | 5.4 Compliance | Low | Privacy rights and consequences |
| 6 | 5.5 Audit and assessment | Medium | Last. Engagement types and penetration test terms |

**Skim:** control numbers inside frameworks, and the text of laws. The objectives name no specific law or framework in this domain, except the three attack models in 5.5.

---

## 5.1 Governance, risk and compliance artifacts

### Five kinds of document

| Document | Answers | Mandatory? | Example |
|----------|---------|-----------|---------|
| **Policy** | What and why | Yes | "All company laptops must be encrypted" |
| **Standard** | Exactly how much or which | Yes | "Use AES-256 full disk encryption" |
| **Procedure** | Which steps | Yes | "1. Open settings. 2. Turn on..." |
| **Guideline** | What we advise | No | "Consider a privacy screen when traveling" |
| **Plan** | What we do when something happens | Yes, when it applies | Disaster recovery plan |

Listen for the wording. *Must*, in general terms, is a policy. A measurable *must* is a standard. Numbered steps are a procedure. *Should* or *recommended* is a guideline.

Managers approve policies, and policies change rarely. Procedures change with every software update. That is why they are separate documents: nobody wants a board vote because a button moved.

### What falls under each

**Guidelines:** benchmarks (recommended secure settings), advisories (warnings about current problems), implementation guides (how to deploy a product well) and reference architecture (a proven design to copy).

**Standards:** baselines (the minimum every system must meet), passwords, physical security, encryption, and **requests for comments (RFCs)**, the documents that define internet protocols.

**Procedures:** **standard operating procedures (SOPs)** for routine work, and **runbooks**, which are detailed technical steps for a particular operation or alert. A *playbook* (4.7) is wider: it covers who does what in a whole incident and may call several runbooks.

**Plans:** business continuity and disaster recovery, covered in [3.4](03-security-architecture.md#34-resilience-and-recovery).

**Policies:**

| Policy | Covers |
|--------|--------|
| **Acceptable use (AUP)** | What staff may do with company systems |
| **Bring your own device (BYOD)** | Personal devices for work: enrolment, and what may be wiped |
| **Clean desk** | No papers or unlocked screens left out |
| **Information security** | The top-level policy the others rest on |
| **Incident response** | Who is responsible and what must be reported |
| **Data classification and retention** | Labels, and how long to keep things |
| **Access control** | How access is requested, approved and removed |
| **Data disposal** | How media and papers are destroyed |
| **Vulnerability disclosure** | How outsiders may report flaws |
| **Privacy** | How personal data is handled |

**Example:** an employee used a work laptop to sell concert tickets and says nobody told them not to. The document that should have existed, and been signed, is the acceptable use policy.

---

## 5.2 Risk management

### The process

Identify, assess, analyze, record, treat, review. Then do it again, because things change.

1. **Risk identification** - list the assets, what could happen to them, and which **stakeholder owns** each risk.
2. **Risk assessment** - **score** each risk and put it in a **category**, such as financial, legal or operational.
3. **Risk analysis** - weigh likelihood and impact, allowing for **current mitigations**.
4. **Risk register** - write it all down and **review** it regularly.
5. **Risk treatment** - decide what to do.

The **risk owner** must be someone with the authority to decide and the budget to act. That is a business leader, rarely the analyst who found it.

### Qualitative and quantitative

- **Qualitative analysis** - uses words or ranks, such as high, medium and low. Quick, works with little data, but subjective.
- **Quantitative analysis** - uses money and numbers. Better for comparing costs, but needs good data.

### The formula

- **Single loss expectancy (SLE)** - the cost of one occurrence.
- **Annualized rate of occurrence (ARO)** - how many times a year you expect it.
- **Annualized loss expectancy (ALE)** - the expected cost per year: SLE multiplied by ARO.

SLE is often worked out as *asset value x exposure factor*, where exposure factor is the share of the asset lost. Those two terms are not in the SY0-801 list, but a question may hand you the numbers.

**Worked example 1.** A stolen laptop costs $3,000 to replace and clean up. The company loses 12 a year. ALE = $3,000 x 12 = $36,000. A tracking service costs $10,000 a year and should cut losses to 4 a year. New ALE = $12,000. Saving = $36,000 - $12,000 = $24,000, minus the $10,000 cost, so $14,000 a year better off. Worth it.

**Worked example 2.** A flood would destroy 40% of a $500,000 warehouse system, and is expected once in 20 years. SLE = $500,000 x 0.4 = $200,000. ARO = 1/20 = 0.05. ALE = $10,000. A $30,000-a-year flood barrier costs more than the expected loss, so insurance may make more sense.

The usual mistake is ARO. "Once every five years" is 0.2, not 5.

### Treatment

| Option | Meaning | Example |
|--------|---------|---------|
| **Mitigate** | Reduce likelihood or impact | Add MFA |
| **Transfer** | Move the financial cost to someone else | Insurance, a contract |
| **Accept** | Live with it, on record, signed by the owner | Old printer with little exposure |
| **Avoid** | Stop the activity | Stop collecting ID numbers |

Transfer moves the *cost*, not the *accountability*. If your vendor leaks your customers' data, your customers still blame you. And accepting is a decision that somebody makes. Not noticing a risk is not acceptance.

**Avoid or mitigate?** If the activity stops, avoid. If it continues more safely, mitigate.

### Business-level considerations

- **Risk appetite** - how much risk the organization is willing to take to reach its goals. A start-up's is high; a hospital's is low.
- **Residual risk** - what is left after controls. It is never zero, and someone must accept it. The risk before any controls is called *inherent risk*.
- **Business impact analysis (BIA)** - works out which functions matter most and what it costs when they stop. It produces the RTO and RPO targets, so it comes *before* the recovery plan.
- **Stakeholder involvement:** the people affected know things you do not.
- **Management oversight** - leaders review risk and make decisions.
- **Regulatory and legal:** some risks cannot simply be accepted, because the law requires the control.

**Risk register** entries normally hold a description, likelihood, impact, score, owner, current mitigation, treatment and review date. It is also a **communication** tool: it gives everyone the same picture.

**[📖 NIST SP 800-30 Rev. 1, Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)** - likelihood, impact and how to assess them

---

## 5.3 Third-party risk

Your vendors' weaknesses become yours. Their access is real access, and their breach is your headline.

### Choosing a vendor

| Document | You are asking |
|----------|----------------|
| **Expression of interest (EOI)** | Who would like to be considered? |
| **Request for information (RFI)** | What can you do? |
| **Request for proposal (RFP)** | How would you solve our problem? |
| **Request for quote (RFQ)** | How much for exactly this? |

They run from vague to precise. If you know exactly what you want and need a price, use an RFQ. If you have a problem and want solutions, use an RFP.

- **Due diligence** - checking a vendor *before* signing: security reports, finances, past breaches, references.
- **Conflict of interest** - someone's private interest could influence the decision, such as a manager whose sister owns the vendor. They must declare it and step out of the decision.

### Agreement types

| Agreement | Purpose | Clue |
|-----------|---------|------|
| **SLA**, service-level agreement | Promises a level of service, often with penalties | "99.9% uptime or a credit" |
| **SLO**, service-level objective | The specific target that is measured | "Answer within 200 ms" |
| **MOU**, memorandum of understanding | States shared intentions; usually not binding | "We plan to work together" |
| **MOA**, memorandum of agreement | More specific: who will do what | "You supply staff, we supply space" |
| **NDA**, non-disclosure agreement | Keeps information secret | Before sharing plans |
| **MSA**, master services agreement | General terms for all future work | "We will use them for several projects" |
| **SOW**, statement of work | One project: tasks, deliverables, dates | Sits under an MSA |

**SLA or SLO?** The SLO is the number. The SLA is the contract that contains it and says what happens when it is missed. **MSA or SOW?** The MSA is signed once; each project adds a SOW.

### Watching the vendor

- **Right to audit** - a contract clause that lets you, or someone you appoint, check the vendor's controls. If it is not in the contract, you cannot insist later.
- **Service-level monitoring** - measure what they promised yourself; do not rely only on their report.
- **Vendor registry** - one list of all vendors, what data they hold, what access they have and when they were last reviewed.
- **Vendor assessment** - questionnaires and reviews, repeated on a schedule. Questionnaires are only as honest as the person who filled them in.
- **Compliance attestation** - a formal statement that controls are in place, ideally from an independent auditor.
- **Vendor penetration testing** - you need the vendor's written permission, and the cloud provider's rules may apply too. Often you read a summary of their own test.

Review vendors by risk. The payroll provider deserves far more attention than the plant-watering company, unless the plant-watering company has a badge for the server room.

### Limitations and constraints

- **Staffing limitations** and **resource availability** - do they have enough people? Do you have enough to supervise them?
- **Environment:** can their service work in your setting?
- **Legal and regulatory factors:** are they allowed to handle this data?
- **Geography and jurisdiction:** whose courts and laws apply?
- **Financial, return on investment (ROI)** - is the benefit worth the price?
- **Vendor lock-in** - how hard is it to leave? Ask for data export in a standard format before you sign.
- **Assurance mechanisms** - what proof will you get, such as audit reports and certifications?

### Rules of engagement

Written before any test: what is in scope, what is forbidden, when, who to call if something breaks, and how results are protected. The signed permission is what separates a penetration tester from a criminal.

**[📖 NIST SP 800-161 Rev. 1, Supply Chain Risk](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)** - managing supplier risk

---

## 5.4 Compliance

### Training people to comply

- **Data handling** - how to label, share, store and destroy information.
- **Anti-money laundering and counter-terrorism financing (AML/CTF)** - knowing customers and reporting suspicious payments. Mostly for banks and payment companies.
- **Anti-bribery** - gifts, favors and payments that could buy a decision.

### Monitoring

- **Attestation** - a formal declaration that something is true, such as "our controls meet this standard". Someone puts their name to it.
- **Acknowledgement** - a person confirms they received and understood something, such as signing the AUP. It makes "nobody told me" a weak excuse.

### When you do not comply

| Consequence | Example |
|-------------|---------|
| **Financial** | Fines |
| **Reputational damage** | Customers leave |
| **Legal** | Lawsuits |
| **Contractual** | A client ends the contract; you lose the right to take cards |
| **Sanctions** | Restrictions imposed by an authority |
| **Loss of license** | You may no longer operate at all |

### Privacy

People have rights over their personal data. The list follows the pattern of laws like the GDPR.

- **Right to be forgotten** - a person can ask for their data to be erased. It has limits: records the law makes you keep must be kept.
- **Opt-in** - nothing happens until the person agrees. Protects privacy more.
- **Opt-out** - it happens unless the person objects.
- **Data correction** - wrong information must be fixed.
- **Processing restriction** - keep the data, but stop using it for now, for example while a dispute is settled.
- **Processing prevention** - the person objects, and a particular use must stop, such as direct marketing.
- **Ownership:** who is accountable for the data.

**Controller or processor?** The **controller** decides why and how data is used. The **processor** handles it on the controller's instructions. A shop that hires an email company is the controller; the email company is the processor. If the email company starts using the list for its own purposes, it is acting as a controller and is in trouble.

### Legal compliance

- **Legal hold** - keep everything related to an expected or current case, and *stop automatic deletion*. It overrides the normal retention schedule.
- **Legal order** - a court or authority requires something, such as handing over records. Send it to the legal team at once.
- **Data retention requirement** - a law says how long to keep something. Both too short and too long can break rules.

**Example:** the email system deletes messages after 90 days. A lawsuit is announced. First action: apply a legal hold to the accounts involved, so that the nightly deletion does not destroy evidence.

What if a customer asks to be forgotten while under a legal hold? The hold wins for the data it covers. Explain, and delete when it ends.

**Go deeper:** our [GDPR](../../../../resources/compliance-guides/gdpr.md), [HIPAA](../../../../resources/compliance-guides/hipaa.md) and [PCI DSS](../../../../resources/compliance-guides/pci-dss.md) guides. They are well beyond what the exam needs.

---

## 5.5 Audit and assessment

An **audit** checks against a set of criteria and gives a formal result. An **assessment** looks for how well things work and what to improve. Audits ask "do you meet the rule?"; assessments ask "how are we doing?"

### Gathering data

- **Sampling** - checking some, not all. Choose at random, or you will only see what someone wants you to see.
- **Questionnaires and surveys** - reach many people cheaply; people may give the answer they think you want.
- **Interviews** - detail, and a chance to ask follow-up questions.
- **Assertion** - a claim by management that something is true. The auditor's job is to test it.
- **Reference sources** - shared models that give everyone the same language.

| Reference | What it is | Use it to |
|-----------|-----------|-----------|
| **MITRE ATT&CK** | A large catalog of real attacker tactics and techniques | Find gaps in your detection |
| **Cyber Kill Chain** | Seven stages in order, from reconnaissance to actions on objectives | See how early you can break an attack |
| **Diamond Model of Intrusion Analysis** | Four linked corners: adversary, capability, infrastructure, victim | Connect evidence and identify who is behind it |

*Seven stages of the Kill Chain:* reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives.

If you have studied older material: ATT&CK's Enterprise tactics now include Stealth and Defense Impairment, where there used to be one called Defense Evasion. The exam needs you to know what ATT&CK is *for*, not to recite it.

**[📖 MITRE ATT&CK Enterprise tactics](https://attack.mitre.org/tactics/enterprise/)** - the current list
**[📖 Lockheed Martin Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)**
**[📖 The Diamond Model paper (PDF)](https://www.activeresponse.org/wp-content/uploads/2013/07/diamond.pdf)**

### Scoping

- **Audit charter** - the document that gives auditors their authority, independence and access.
- **Audit frequency** - how often. Driven by law, contract and risk.

### Engagement types

- **Gap analysis** - compares where you are with where you need to be. Do it *before* a certification audit.
- **Internal audit** - done by your own organization: **compliance** checks, **self-assessments**, and the **audit committee**, the board members who oversee audits and to whom auditors report.
- **External audit** - done by outsiders: **examinations**, **assessments**, **regulatory** reviews and **independent third-party audits**. More credible, because they have no stake in the result.
- **Benchmarking** - comparing yourself with others or with a published norm.

Independence is the theme. People should not audit their own work. If a customer wants proof they can trust, choose an independent third-party audit over a self-assessment.

### Penetration testing

A scan finds possible weaknesses. A **penetration test** tries to use them, with permission.

| Term | Meaning |
|------|---------|
| **Known environment** | Testers get full information. Thorough and efficient (once called white box) |
| **Partially known environment** | Testers get some, such as an ordinary user account (gray box) |
| **Unknown environment** | Testers get nothing. Most like a real outsider (black box) |
| **Physical** | Tests doors, badges and guards |
| **Offensive** | The attacking side (red team) |
| **Defensive** | The defending side (blue team) |
| **Integrated** | Both working together and sharing what they learn (purple team) |

**Reconnaissance** comes first. **Passive** means gathering information without touching the target: public records, job advertisements, social media. **Active** means contact: port scans, probing a website. Passive cannot be noticed by the target; active can. Looking up public DNS records in an outside database is passive; scanning the company's addresses is active.

### Frameworks and standards

- **Industry-based** - for a sector, such as PCI DSS for payment cards.
- **International** - used across borders, such as ISO/IEC 27001.
- **Region-specific** - tied to a place, such as the EU's NIS2 directive.

CompTIA names the three kinds but no examples. If a question describes a company that takes cards in one country and wants a certificate recognized worldwide, match the need to the kind.

### Functional and behavioral testing

CompTIA lists both without definitions. In common use:

- **Functional testing** - does the control do what it should? Try to sign in with the wrong password: is it refused?
- **Behavioral testing** - how does the system, or a person, act under realistic or unexpected conditions? Send a fake phishing email: do people report it?

**[📖 NIST SP 800-115, Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final)** - planning tests and rules of engagement

---

## 5.6 Security awareness

The one "given a scenario" objective in this domain: you get a problem with how people behave, and choose the training that fits.

### Types of training

| Type | When | Example |
|------|------|---------|
| **Initial / onboarding** | On joining, before getting access | Policies, how to report |
| **Ongoing** | Regularly, for everyone | Short monthly reminders |
| **Targeted** | For a group with a particular risk | Payment fraud for finance |
| **Corrective** | After a mistake | Coaching someone who clicked |

Corrective training should teach, not shame. If people are punished for clicking, they stop *reporting*, and then you find out from the attacker.

### Delivery

- **Learning management system (LMS)** - online courses with automatic records of who finished. Good for large numbers and proof of compliance.
- **Self-service portal** - material people look up when they need it.
- **One-to-one** - personal coaching. Effective and expensive; suits executives and corrective training.
- **One-to-many** - a talk or webinar. Efficient; less personal.

### Does it work?

- **Metrics:** click rate, *report* rate and time to first report.
- **Managerial reports** - results by team, so managers can act.
- **Personnel behavior risk scoring** - a score for a person or team built from behavior, such as failed simulations and policy violations, used to direct help. Handle it fairly and privately.

"Everyone completed the course" measures attendance, not behavior. Report rate is the better sign: one quick report can protect the whole company, even if a few others clicked.

### Topics

Social engineering; emerging topics such as deepfakes; password and credential management; remote, teleworking and hybrid work; BYOD; **business email compromise (BEC)**; removable media and cables; situational awareness; and operational security.

- **Business email compromise (BEC)** - a real or convincingly faked business mailbox is used to redirect money or data. Often no link and no malware, so filters miss it. The defense is to confirm payment changes by a known phone number.
- **Removable media and cables** - unknown USB sticks, and charging cables with hidden electronics. Use your own charger.
- **Situational awareness** - noticing what is around you: the stranger in the corridor, the person behind you on the train.
- **Operational security** - not giving away useful details, such as a badge in a photo or travel plans in a post.

**Worked scenario.** Simulations show that accounts payable clicks three times as often as everyone else, and one person entered a password twice. Best response: *targeted* training on invoice fraud for that team, *corrective* one-to-one help for that person, a required call-back before changing bank details, and a quarterly report of click and report rates. Repeating the annual course for all 2,000 staff is the weak answer: it ignores what the data told you.

**[📖 NIST SP 800-50 Rev. 1, Learning Programs](https://csrc.nist.gov/pubs/sp/800/50/r1/final)** - building and measuring a program

---

## Check yourself

1. *"Passwords must have at least 15 characters." Policy, standard, procedure or guideline?* Standard: mandatory and measurable.
2. *$20,000 per event, once every four years. ALE?* $20,000 x 0.25 = $5,000.
3. *Insurance is which treatment?* Transfer.
4. *General terms signed once, with each project added later?* MSA, with a SOW for each project.
5. *A lawsuit is coming and mail is deleted automatically. First step?* Legal hold.
6. *Testers receive an ordinary user's login and nothing else.* Partially known environment.
7. *Reading the target's job ads?* Passive reconnaissance.
8. *Who accepts residual risk?* The risk owner, not the security analyst.

**Go deeper:** [risk management basics](../../../../learn/concepts/risk-management-basics.md), [security awareness training](../../../../learn/concepts/security-awareness-training.md), [penetration test vs red team](../../../../learn/concepts/red-team-vs-penetration-test-vs-purple-team.md)

**Next:** [practice questions](../../../../resources/practice-questions/comptia-security-plus.md), or [still sitting SY0-701?](06-sy0-801-changes.md)
