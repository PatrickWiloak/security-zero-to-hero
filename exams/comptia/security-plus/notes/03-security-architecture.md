---
last-updated: 2027-01-01
applies-to: SY0-801 (Security+ V8), objectives document version 2.0
difficulty: beginner
reading-time: 40 min
---

# Domain 3: Security Architecture (19%)

Four objectives about designing things so that they are hard to break into and quick to recover. The questions are about trade-offs: every design gives something and costs something, and the scenario tells you which matters more.

| Order | Objective | Effort | Advice |
|-------|-----------|--------|--------|
| 1 | 3.4 Resilience and recovery | Low | RTO, RPO, MTTR, MTBF and site types are quick, reliable marks |
| 2 | 3.3 Protecting data | Medium | Roles and methods are matching exercises |
| 3 | 3.1 Architecture models | Medium | For each model, learn one strength and one weakness |
| 4 | 3.2 Managing the architecture | High | The scenario objective. Practice placing devices and choosing access methods |

**Skim:** RAID arithmetic, cloud product names, network cabling. None of them appears in the objectives.

---

## 3.1 Architecture models and their trade-offs

### Cloud

**Responsibility** is the first thing to settle. The provider secures the cloud itself, such as buildings, hardware and the virtualization layer. You secure what you put in it. How much is yours depends on the service:

| | You manage | Provider manages |
|---|-----------|------------------|
| **Infrastructure as a service (IaaS)** | Operating system, patches, applications, data, accounts | Hardware, network, virtualization |
| **Platform as a service (PaaS)** | Your application code, data, accounts | Also the operating system and runtime |
| **Software as a service (SaaS)** | Your data, accounts and settings | Nearly everything else |

Two things are *always* yours: your data and who can access it. "The cloud provider should have protected our public bucket" is never the right answer.

**Deployment models:**

- **Public cloud** - shared infrastructure open to any customer. Cheap and scalable; you depend on the provider's separation between tenants.
- **Private cloud** - used by one organization. More control, more cost, more work.
- **Community cloud** - shared by organizations with a common need, such as several hospitals with the same compliance rules.
- **Hybrid cloud** - two or more of these connected, often on-premises plus public. Flexible, but the connection and the two sets of policies are the weak points.
- **Multicloud** - services from more than one provider. Avoids depending on one vendor; harder to secure consistently, because every provider's permissions work differently.

**Serverless** means you upload code and the provider runs it when needed. There is no server for you to patch, but your code, its permissions and its libraries are still yours. The common mistake is giving every function broad permissions.

**Infrastructure as Code (IaC)** describes servers and networks in files that a tool applies. Security likes it because every environment is built the same way, changes are reviewed in version control, and you can rebuild quickly. The risk is scale: one mistake in a template is deployed everywhere, and secrets sometimes end up in the files. Scan templates before they run.

### Other models

| Model | Strength | Weakness |
|-------|----------|----------|
| **On-premises infrastructure** | Full control, data stays with you | You pay for and patch everything, including power and physical security |
| **Microservices** | One service can fail or be fixed alone | Many more connections to secure; services must authenticate to each other |
| **OT (operational technology)** | Runs physical processes reliably for decades | Hard to patch, cannot simply be rebooted; safety and availability come first |
| **Air-gapped network** | No network path in from outside | Updates and data move by hand, so USB media becomes the vector |
| **Logical segmentation** | Flexible and cheap: VLANs, firewall rules, software-defined rules | A misconfiguration can join the segments |
| **Physical segmentation** | Separate hardware, very hard to cross | Expensive and slow to change |

**OT deserves care.** In an office, an automatic reboot for a patch is an annoyance. In a water plant it can stop a pump. The right answer for OT is usually isolation, tightly controlled access and passive monitoring, with patching only in planned shutdowns. Actively scanning OT can crash fragile controllers.

**[📖 NIST SP 800-82 Rev. 3, Guide to OT Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)** - why OT is treated differently
**[📖 NIST SP 800-145](https://csrc.nist.gov/pubs/sp/800/145/final)** - the official cloud definitions, including community cloud

### Considerations CompTIA lists

Questions present a situation and two reasonable designs, and one consideration decides it.

**Technical**

- **Availability:** is it up when needed?
- **Resilience:** does it keep working, or recover by itself, when part of it fails?
- **Ease of recovery:** how quickly can you rebuild it? IaC and snapshots help; hand-built servers do not.
- **Proprietary or open source:** proprietary gives vendor support but you cannot inspect it. Open source can be inspected and has no license fee, but you need people to support it. Neither is automatically more secure.
- **Usability:** if security is too painful, people go around it.
- **Compute:** is there enough processing power, for example for encryption on a small sensor?
- **Power requirements:** batteries in IoT devices, electricity and cooling in a data center.

**Business**

- **Data sovereignty** - data is subject to the laws of the country where it is stored. This can decide the cloud region for you.
- **Data classification:** the more sensitive the data, the stricter the design.
- **Cost:** including staff time and the cost of leaving later.
- **Ownership:** who is accountable for the system and its data?
- **Environmental requirements:** temperature, humidity, flood risk, space.
- **Scalability:** can it grow and shrink with demand?
- **Risk:** does what remains fit what the business will accept?

**Example:** a clinic in Germany wants cheap hosted records. A provider offers a low price in a region outside the EU. The consideration is data sovereignty, and no amount of encryption makes the question go away on its own. Choose a provider with a suitable region and contract.

---

## 3.2 Managing the security architecture

### Where things go

**Device placement** means putting a control where it can see or stop the traffic it is meant for.

```mermaid
flowchart LR
    I[Internet] --> F1[Edge firewall]
    F1 --> D["Screened subnet: web server behind a WAF"]
    D --> F2[Internal firewall]
    F2 --> A[Application and database zone]
    F2 --> U[User zone]
    M["Management network (out of band)"] -.-> F1
    M -.-> F2
    M -.-> A
```

*Public servers sit in a screened subnet between two firewall checks. The database is never directly reachable from the internet, and administrators use a separate network.*

- **Security zone** - a group of systems with the same level of trust, with controls at the border. Typical zones: internet, screened subnet, users, servers, guests, IoT, management.
- **Screened subnet** - also called a DMZ. Holds servers the public must reach, so that breaking into one does not put the attacker on the internal network.
- **Attack surface** - everything an attacker can reach. Good placement shrinks it: fewer public addresses, fewer open ports.
- **Diversity** - using different vendors or technologies at different layers so one flaw does not open all of them. The cost is more to learn and maintain.

**Placement questions you should be able to answer:**

| Need | Where |
|------|-------|
| Protect a web application from SQL injection | WAF directly in front of the web servers |
| *Block* attacks on the network | IPS inline, so traffic passes through it |
| *Watch* without any risk of stopping traffic | IDS on a mirror port or tap |
| Let administrators reach servers safely | A hardened jump server in the management zone |
| Stop a guest's laptop reaching servers | Separate guest zone |

### Failure modes

What should happen when a control itself breaks?

- **Fail-open** - traffic continues unprotected. Chosen when availability matters more.
- **Fail-closed** - traffic stops. Chosen when security matters more.

The scenario decides. A firewall in front of payment data should fail closed. An electronic door on an exit route must let people *out* when power fails, because safety beats security, even if it keeps people from getting in.

### Zero Trust architecture in practice

CompTIA lists three parts, and access needs all of them:

1. **User authentication** - strong MFA, repeated when risk changes.
2. **Device management** - **health** (is it patched, encrypted, running EDR?) and **inventory** (do we know this device at all?).
3. **Application access control** - permission to *this application*, not to the whole network.

**Example:** Priya signs in with a passkey from a company laptop and opens the HR system. Later the same valid login comes from an unknown tablet, and access is refused. The password was right and the user was right. The device was not in the inventory, and that is enough.

### Secure communication and access

- **Virtual private network (VPN)** - an encrypted tunnel to a network. *Site-to-site* joins two offices; *remote access* joins one user. A weakness is that, once in, the user may reach far more than they need.
- **Tunneling** - wrapping one protocol inside another to carry it across a network. A tunnel is not automatically encrypted. Full tunnel sends all traffic through the company, so it can be inspected; split tunnel sends only company traffic, which is faster but leaves the rest unseen.
- **Remote access** - reaching systems from elsewhere. Use MFA, a gateway and logging, and never put RDP straight on the internet.
- **User management and user access** - accounts are created, changed and removed on time, and each has least privilege.
- **End-to-end encrypted messaging** - only the people in the conversation can read it, not even the service provider. Good for privacy; harder for a company that must keep records.
- **Out-of-band management** - administering equipment over a separate network. If attackers control or flood the main network, you can still reach the devices, and they cannot reach your management ports.
- **Secure file transfer** - use SFTP (over SSH, TCP 22) or FTPS (FTP over TLS). Plain FTP sends passwords in clear text.
- **Security Service Edge (SSE)** - security delivered from the cloud, close to the user: a secure web gateway, a cloud access security broker (CASB) and Zero Trust network access. Add SD-WAN networking and the combination is called SASE. Only SSE is named in the objectives.

**VPN or SSE?** "Remote staff need one internal application and must not reach anything else" points to Zero Trust network access, which is part of SSE. "Connect a branch office's network to head office" points to a site-to-site VPN.

### Insecure protocols and what replaces them

Ports are not listed in the SY0-801 objectives. They still turn up as clues in log and firewall questions, so learn this short list and no more.

| Insecure | Port | Use instead | Port |
|----------|------|-------------|------|
| HTTP | TCP 80 | HTTPS | TCP 443 |
| Telnet | TCP 23 | SSH | TCP 22 |
| FTP | TCP 20, 21 | SFTP, or FTPS (implicit) | TCP 22, or TCP 990 |
| LDAP | 389 | LDAPS (or LDAP with StartTLS on 389) | TCP 636 |
| SNMP v1, v2c | UDP 161, 162 | SNMPv3 | UDP 161, 162 |
| IMAP | TCP 143 | IMAPS | TCP 993 |
| POP3 | TCP 110 | POP3S | TCP 995 |
| SMTP submission without TLS | TCP 587 | Submission with TLS | TCP 465, or 587 with StartTLS |

Also worth recognizing: DNS 53, RDP TCP 3389, SMB TCP 445, Kerberos 88.

**[📖 IANA port number registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)** - the official assignments

### Identity management

- **Group Managed Service Account (gMSA)** - a Windows account for services, whose password Active Directory generates and changes automatically, and which several servers can share. It fixes the service account whose password was set years ago and is known to three people who left.
- **Least privilege access accounts** - administrators use an ordinary account for email and a separate one for admin work, so a phishing email never lands in a privileged session.
- **Privilege creep** - people collect permissions as they change jobs and nobody removes the old ones. Regular access reviews fix it.

**Example:** Lee moved from payroll to marketing two years ago and can still approve salaries. Nobody did anything malicious. That is privilege creep, found by an access review and prevented by removing old rights whenever someone moves.

**[📖 Microsoft: gMSA overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview)** - how the password is managed

---

## 3.3 Protecting data

### Types and states

- **Structured data** - organized in fields and rows, such as a database table. Easier to find, label and protect.
- **Unstructured data** - documents, emails, images, chat. Most of what a company has, and much harder to control because sensitive facts can be anywhere in it.

| State | Example | Main protection |
|-------|---------|-----------------|
| **At rest** | Files on a disk, a backup | Encryption at rest, access control |
| **In transit** | An email being sent | TLS, IPsec |
| **In use** | Data open in memory | Access control, secure enclaves, locked screens |

Data in use is the hardest to protect, because it normally has to be decrypted to be worked on.

### Classifications

CompTIA lists: **public, sensitive, confidential, restricted, critical, secret** and **top secret**. There is no universal order, because each organization defines its own. What you can rely on:

- *Public* can be released without harm.
- *Secret* and *top secret* are government-style labels, with top secret the higher.
- *Critical* is usually about availability: the business stops without it.
- The others depend on the policy given in the question.

Classification comes first because it decides everything else: who may see the data, how it is stored, and how it is destroyed. Over-classifying is also a failure. If everything is top secret, people stop respecting the label.

### Methods

| Method | What it does | Reversible? | Typical use |
|--------|--------------|-------------|-------------|
| **Encryption** | Scrambles with a key | Yes, with the key | Almost everything |
| **Hashing** | One-way fixed-length value | No | Checking integrity, comparing values |
| **Tokenization** | Swaps the value for a meaningless token; the real one sits in a protected vault | Yes, through the vault | Card numbers in a shop |
| **Masking** | Shows only part: `**** **** **** 4242` | Not from the masked copy | Screens, receipts, test data |
| **Deidentification** | Removes what links data to a person | Sometimes, by combining with other data | Research |
| **Obfuscation** | Makes data hard to understand | Often | Extra layer only |
| **Data transpose** | Rearranges or swaps values so that records no longer match real people | Depends on the method | Test data |
| **Filtering** | Removes or blocks sensitive content before it moves | Not applicable | Outbound email, logs |

CompTIA does not define "data transpose". The description above is the usual meaning of transposing or shuffling data; if you meet the term, think *rearranged*, not *encrypted*.

**Tokenization or encryption?** An encrypted card number can be decrypted by anyone with the key. A token has no mathematical link to the card number, so stealing the shop's database gives the thief nothing. That is why payment systems prefer tokens.

**Deidentified is not the same as anonymous.** Remove the names from a medical dataset and a birth date, gender and postal code may still point to one person.

### Who does what: data roles

| Role | Responsibility | Think of |
|------|----------------|----------|
| **Data owner** | Accountable for the data; decides classification and who gets access | Head of HR for employee records |
| **Data custodian** | Runs the protection: backups, encryption, permissions | IT team |
| **Data steward** | Looks after quality, meaning and correct use | Analyst who keeps the customer list accurate |
| **Data operator** | Works with the data day to day under set rules | Clerk entering orders |
| **Data controller** | Decides *why and how* personal data is processed | The shop that collects it |
| **Data subprocessor** | A company hired by the processor to do part of the work | The processor's hosting provider |

A **processor** handles personal data for the controller. CompTIA lists it under 5.4. The chain is controller, then processor, then subprocessor.

**Owner or custodian?** The owner *decides*, the custodian *does*. If the question says "determines who should have access", it is the owner, even when someone in IT clicks the button.

### Handling, life cycle and compliance

- **Marking and labeling** - putting the classification on the data, as a visible header or as metadata, so that people and DLP tools know how to treat it.
- **Geofencing** - allowing or blocking access based on location.
- **Data location and placement** - which country, which system, which zone. Put sensitive data where the strongest controls are.
- **Endpoints** - laptops and phones are where data leaks. Use disk encryption, DLP and remote wipe.

**Life cycle: creation, management, distribution, retention, disposal.** Classify at creation. Share only with those who need it. Keep it as long as law and policy require and no longer, because data you no longer have cannot be stolen. Dispose of it so that it cannot be recovered (see [4.2](04-security-operations.md#42-asset-management)).

**Data compliance** depends on the kind of data. Match the type to the rule:

| Data | Example rule |
|------|--------------|
| Health data | HIPAA in the United States |
| Personal information | GDPR in the EU |
| Financial, payment cards | PCI DSS, an industry *standard* and not a law |
| Child or minor data | COPPA in the United States, for children under 13 |
| Intellectual property | Contracts, patents, trade secret law |
| Legal data | Privilege rules, legal hold |

CompTIA lists the data types, not these laws by name. Learn one example for each and stop there.

---

## 3.4 Resilience and recovery

### The four numbers

Learn these first. They are easy marks and come up in scenarios.

- **Recovery time objective (RTO)** - the longest the system may be down. It looks *forward* from the failure.
- **Recovery point objective (RPO)** - the most data you may lose, measured in time. It looks *back* from the failure to the last good copy.
- **Mean time to repair (MTTR)** - the average time to fix something once it breaks.
- **Mean time between failures (MTBF)** - the average running time between breakdowns. Higher is better.

```mermaid
flowchart LR
    B["Last good backup 09:00"] -- "RPO: data lost" --> X["Failure 11:30"] -- "RTO: time down" --> R["Service restored 13:30"]
```

*The data entered between 09:00 and 11:30 is lost (2.5 hours), and the service was down for two hours.*

If the RPO is one hour, those 09:00 backups were not frequent enough. To fix RPO, copy data more often. To fix RTO, recover faster. Questions love to offer the fix for the wrong one: a hot site with last night's backup still loses a day of data.

**Worked example.** A device runs 980 hours between failures on average and takes 20 hours to repair. Availability = MTBF / (MTBF + MTTR) = 980 / 1000 = 98%. You are unlikely to need the formula; the point is that faster repair improves availability as surely as fewer failures.

### Recovery sites

| Site | What is ready | Time to take over | Cost |
|------|---------------|-------------------|------|
| **Hot** | Equipment running, data nearly current | Minutes to hours | Highest |
| **Warm** | Equipment in place, data must be restored | Hours to days | Medium |
| **Cold** | Space, power and cooling only | Days to weeks | Lowest |

The times are typical, not official. **Environmental** considerations matter too: a second site in the same flood zone or on the same power grid fails along with the first.

### Platform diversity

Using different **vendor platforms**, **hardware** or **virtualization** products means that one bug or one failed update does not take down everything. The price is more skills and more patching.

### Redundancy

- **Load balancing** - spreads work across servers and stops sending to one that fails its health check.
- **Clustering** - servers acting as one. Active-active shares work; active-passive keeps one waiting.
- **Autoscaling** - adds or removes capacity with demand. It can also run up a large bill during a DDoS attack, so set a limit.
- **High availability** - a design goal: no single point of failure.
- **Multicloud systems** - survive one provider's outage, at the cost of complexity.

**Power** has its own ladder:

- **Surge protector** - absorbs voltage spikes. Gives no power at all in an outage.
- **Uninterruptible power supply (UPS)** - battery for minutes, long enough to shut down cleanly or for a generator to start.
- **Power generator** - runs for hours or days on fuel, but takes time to start.
- **Redundant power supply (RPS)** - a second power unit in the same device, ideally on a different circuit.

"The generator takes 30 seconds to start and servers crash in the meantime" needs a UPS. "The power unit in the server failed" needs an RPS.

### Storage and backups

Redundant **storage** such as RAID or replication keeps running when a disk fails. **It is not a backup.** If someone deletes a file or ransomware encrypts it, the mirror copies the damage faithfully.

| Backup type | Copies | Backup speed | Restore needs |
|-------------|--------|--------------|---------------|
| **Full** | Everything | Slowest | The full backup only |
| **Differential** | Changes since the last *full* | Medium, grows daily | The full plus the latest differential |
| **Incremental** | Changes since the last backup of *any* kind | Fastest | The full plus every incremental since |

What CompTIA names:

- **Retention** - how long copies are kept. Attackers may be inside for weeks, so two weeks of backups may all be infected.
- **Immutability** - a copy that cannot be changed or deleted until a set date, even by an administrator. The strongest answer to ransomware, which goes after backups first.
- **Scope** - what is included. Commonly forgotten: cloud and SaaS data, configuration files, encryption keys.
- **Restoration testing** - actually restoring. A backup that has never been restored is a hope, not a control.

A good rule of thumb is 3-2-1: three copies, on two kinds of storage, with one kept elsewhere.

### Testing

From least to most disruptive:

- **Tabletop** - people talk through a scenario. No systems touched. (Listed under 4.7.)
- **Simulation** - people act out the response in a realistic exercise.
- **Parallel processing** - the recovery system runs alongside production and the results are compared. Production is not at risk.
- **Failover** - production really switches over. The best proof, and the most risk.

If the question says "without affecting production", choose parallel or simulation, not failover.

### Disaster recovery, business continuity and capacity

- **Business continuity** - keeping the *business* running during trouble, even on paper forms.
- **Disaster recovery** - restoring the *technology*. It is one part of business continuity.
- **Capacity planning** - making sure there are enough people, technology and infrastructure for normal peaks and for emergencies. Can the VPN cope if everyone works from home tomorrow?

**[📖 NIST SP 800-34 Rev. 1, Contingency Planning](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)** - recovery planning, site types and testing

---

## Check yourself

1. *Down four hours at most, losing 15 minutes of data at most. Name them.* RTO is four hours; RPO is 15 minutes.
2. *Who is responsible for data access settings in SaaS?* You, the customer.
3. *An IDS must not be able to interrupt traffic. Inline or mirror port?* Mirror port.
4. *Who decides the classification of payroll data?* The data owner.
5. *RAID 1 protects against ransomware. True?* False. The mirror is encrypted too.
6. *Which cloud model suits five universities with the same rules?* Community.
7. *An exit door during a power cut?* Lets people out. Safety comes first.
8. *What does SSE include?* Secure web gateway, CASB, Zero Trust network access.

**Go deeper:** [zero trust explained](../../../../learn/concepts/zero-trust-explained.md), [shared responsibility](../../../../learn/concepts/shared-responsibility-model.md), [backup and ransomware resilience](../../../../learn/concepts/backup-and-ransomware-resilience.md)

**Next:** [Domain 4, security operations](04-security-operations.md)
