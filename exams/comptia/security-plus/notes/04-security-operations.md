---
last-updated: 2027-01-01
applies-to: SY0-801 (Security+ V8), objectives document version 2.0
difficulty: intermediate
reading-time: 65 min
---

# Domain 4: Security Operations (27%)

The biggest domain: eight objectives, and five of them start with "given a scenario". This is the daily work of a security team, and it is where study time pays best.

| Order | Objective | Effort | Advice |
|-------|-----------|--------|--------|
| 1 | 4.2 Asset management | Low | Five steps in order. Fifteen minutes |
| 2 | 4.7 Incident response | Medium | Learn the phases, then practice "what comes next?" |
| 3 | 4.4 Alerting and monitoring | Medium | What each tool sees and what it cannot |
| 4 | 4.5 Identity and access management | Medium | Common in questions, and easy to practice |
| 5 | 4.3 Vulnerability management | Medium | A loop: find, rank, fix, verify, report |
| 6 | 4.6 Automation and AI | Medium | New emphasis in V8 |
| 7 | 4.8 Investigation data | Medium | Which log answers which question? |
| 8 | 4.1 Mitigating controls | High | The longest list on the exam. Spread it over several days |

**Skim:** product names, command-line syntax, SIEM query languages. CompTIA is vendor-neutral.

---

## 4.1 Mitigating controls

The question gives a problem and asks for the control that fits *best*. Several answers often help a little. Choose the one that addresses the cause described, with the least side effect.

### The foundations

- **Segmentation** - dividing the network so that one compromised machine cannot reach everything. Limits the damage; does not stop the first break-in.
- **Access controls** - rules about who may reach what, set to deny unless allowed.
- **Hardening** - removing what is not needed and securing what is left: uninstall software, close ports, change default passwords, apply a baseline.
- **Sandboxing** - running something suspicious in an isolated environment to see what it does. Some malware checks for a sandbox and stays quiet, so a clean result is not proof.
- **Monitoring and alerting** - seeing what happens, because prevention will sometimes fail.

**[📖 CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)** - free hardening baselines for common systems

### Deception and disruption

These are traps. Their great strength is few false alarms: no legitimate user has any reason to touch them.

- **Honeypot** - a fake system that attracts attackers.
- **Honeynet** - a whole fake network of them.
- **Honeyfile** - a fake document, such as `passwords.xlsx`, that raises an alert when opened.
- **Honeytoken** - a fake piece of data, such as a made-up API key or customer record, that should never be used anywhere.
- **Canary account** - an account nobody uses. Any sign-in attempt means someone is exploring.

**Example:** you want to know if someone is trying stolen passwords inside the network, without adding work. A canary account called `svc-backup-old` costs nothing, and one alert from it is worth more than a thousand ordinary login failures.

### Endpoint security and device control

| Tool | What it does | Choose it when |
|------|--------------|----------------|
| **Antivirus** | Matches known malware | Basic protection is needed |
| **Endpoint detection and response (EDR)** | Records behavior on each machine and can isolate it | You need to detect *and respond* on endpoints, including fileless attacks |
| **Extended detection and response (XDR)** | Joins endpoint, network, email, identity and cloud signals | An attack crosses several systems |
| **Mobile device management (MDM)** | Enforces settings on phones and tablets, and can wipe them | Phones are lost, or personal devices hold work data |
| **Application control** | Decides which programs may run | You must stop unapproved software |

**Allow list or block list?** An allow list runs only what is approved, so it stops even brand-new malware, but it takes effort to maintain. A block list stops only what is known to be bad. For a fixed-purpose machine such as a payment terminal, use an allow list. For a developer's laptop, a strict allow list may stop work altogether.

### Network access control

**Network access control (NAC)** decides whether a device may join at all.

- **802.1X** - the device or user must authenticate before the switch port or Wi-Fi lets traffic through. Three parts: the supplicant (device), the authenticator (switch or access point) and the authentication server (usually RADIUS).
- **Endpoint posture and compliance** - checks health first: patched, encrypted, EDR running. Failing devices go to a quarantine network to be fixed.
- **Captive portal** - a web page that appears before access is given, common on guest Wi-Fi. It records acceptance of terms; it is not strong security.

"Employees plug in their own devices at their desks" means 802.1X. "Unpatched company laptops must be kept off the network" means posture checking.

### Intrusion detection and prevention

- **Detection (IDS)** - alerts only. Sits beside the traffic.
- **Prevention (IPS)** - blocks. Sits in the traffic path, so a false alarm stops real business.

| | Watches | Sees | Cannot see |
|---|---------|------|------------|
| **NIDS / NIPS** | The network | Traffic between machines | Inside encrypted traffic; what happens on one host |
| **HIDS / HIPS** | One host | Files, processes, logs, decrypted data on that host | Other hosts |
| **Wireless IPS (WIPS)** | The airwaves | Rogue and fake access points | Wired traffic |

Detection works by *signature* (matches known attacks, misses new ones) or *anomaly* (notices what is unusual, catches new attacks, gives more false alarms).

### Firewalls

- **Rule-based** - checks rules from top to bottom and uses the first match. End with "deny everything else".
- **Layer 4** - decides on addresses, ports and protocol. Fast, but cannot tell good web traffic from bad.
- **Layer 7** - understands the application, so it can allow a site but block its file uploads.
- **Web application firewall (WAF)** - a layer 7 firewall for web applications. Stops SQL injection and cross-site scripting.
- **Unified threat management (UTM)** - one box with firewall, IPS, antivirus and web filtering. Simple for a small office, and a single point of failure.
- **Rate limiting** - caps requests per client. Slows brute force, scraping and small floods. It does not stop a huge DDoS that fills your connection before it reaches you.

**Rule order, worked:**

| # | Action | Source | Destination | Port |
|---|--------|--------|-------------|------|
| 1 | Allow | Any | Web server | TCP 443 |
| 2 | Deny | 198.51.100.0/24 | Any | Any |
| 3 | Deny | Any | Any | Any |

Analysts want to block the hostile range 198.51.100.0/24, but it still reaches the web server. Why? Rule 1 matches first. Move rule 2 above rule 1. This shape of problem suits a performance-based question, so practice it until you see it at once.

### Content filtering and data loss prevention

- **Content filter** - blocks web categories or dangerous sites. **Agent-based** filtering follows a laptop anywhere. A **centralized proxy** covers everyone on the network from one place, but misses laptops that go directly to the internet from home.
- **Data loss prevention (DLP)** - recognizes sensitive data, such as card numbers or labeled files, and warns, blocks or logs when it moves by email, upload or USB.

DLP works best after data is classified and labeled. It is also better at stopping accidents than a determined insider with a phone camera.

### Email security

| Standard | Question it answers | How |
|----------|--------------------|-----|
| **Sender Policy Framework (SPF)** | Is this server allowed to send for this domain? | DNS record listing allowed senders |
| **DomainKeys Identified Mail (DKIM)** | Was the message signed by the domain and left unchanged? | Signature checked with a public key in DNS |
| **Domain-based Message Authentication, Reporting, and Conformance (DMARC)** | If checks fail, what should the receiver do, and who gets a report? | DNS policy: `none`, `quarantine` or `reject` |
| **Brand Indicators for Message Identification (BIMI)** | Can the brand's logo be shown? | DNS record. Requires DMARC at quarantine or reject |

```mermaid
flowchart TB
    M[Message arrives claiming example.com] --> S{"SPF passes for a matching domain?"}
    M --> K{"DKIM passes for a matching domain?"}
    S -- yes --> P[DMARC passes]
    K -- yes --> P
    S -- no --> F{Both failed?}
    K -- no --> F
    F -- yes --> A["Apply the policy: none, quarantine or reject"]
```

*One aligned pass, from either SPF or DKIM, is enough for DMARC to pass.*

**Alignment** is the part most people miss. SPF alone checks a hidden envelope address, not the "From" address that the reader sees. DMARC requires the domain that passed to match the visible "From" domain. Without DMARC, a scammer can pass SPF for their own domain while showing yours.

**Rollout:** start at `none` and read the reports to find every legitimate sender, including the newsletter tool everyone forgot. Then move to `quarantine`, and then `reject`. Starting at `reject` blocks your own invoices. And remember what these standards do *not* stop: a lookalike domain such as `examp1e.com`, or a real mailbox that has been taken over.

**[📖 RFC 9989, DMARC](https://www.rfc-editor.org/info/rfc9989)** - the current specification, replacing RFC 7489
**[📖 RFC 7208, SPF](https://www.rfc-editor.org/info/rfc7208)** and **[📖 RFC 6376, DKIM](https://www.rfc-editor.org/info/rfc6376)**
**[📖 BIMI implementation guide](https://bimigroup.org/implementation-guide/)** - the DMARC policy it requires

### Application and repository security

- **Input validation** - accept only what is expected, and check on the *server*. Checks in the browser help users but attackers skip them.
- **Secure cookies** - `Secure` sends the cookie only over HTTPS, `HttpOnly` hides it from scripts, `SameSite` limits sending it from other sites.
- **Static code analysis** - examines source code without running it. Early and cheap; some false alarms; cannot see runtime problems.
- **Code signing** - proves who published the software and that it has not changed. It does not prove the software is safe.
- **Secrets scanning** - looks for passwords and keys in repositories. Best run before the commit is accepted. If one got through, revoke the secret first and clean up after.

Match the cookie flag to the attack: script stealing the session means `HttpOnly`; sniffing on open Wi-Fi means `Secure`; cross-site request forgery means `SameSite`.

### Operating system security

- **Group Policy** - central settings for Windows machines in a domain: password rules, blocked USB storage, screen locks.
- **Security-Enhanced Linux (SELinux)** - mandatory access control on Linux. Even if a web server is compromised, it can touch only what the policy allows. *Enforcing* blocks and logs; *permissive* only logs, which helps when troubleshooting.

If a program fails only when SELinux is enforcing, fix the policy. "Turn SELinux off" is the tempting wrong answer.

---

## 4.2 Asset management

You cannot protect what you do not know you have. Assets are hardware, software *and data*, and the **asset management life cycle** has five steps.

| Step | What happens | Security reason |
|------|--------------|-----------------|
| **Planning and scoping** | Decide what is needed and what rules apply | Security requirements are cheap to add now |
| **Acquisition and procurement** | Buy through an approved process | Avoids counterfeit devices, shadow IT and vendors who stop giving updates |
| **Assignment and accounting** | Record the owner, location and classification | Someone is responsible for patching it |
| **Monitoring and asset tracking** | Keep the inventory current, by scans and tags | Finds lost, unmanaged and unsupported items |
| **Disposal and decommissioning** | Remove data, access and records | Old disks and forgotten servers leak |

**Software** counts too: an inventory answers "are we affected?" within minutes when a library flaw is announced. A **software bill of materials (SBOM)** lists the components inside a product. That term is not in the objectives, but it is how the question is answered in real life.

### Getting rid of data safely

NIST describes three levels, and the choice depends on how sensitive the data is and whether the media leaves your control.

- **Clear** - overwrite using normal commands. Stops simple recovery. Fine for reuse inside the same organization.
- **Purge** - makes recovery infeasible even in a laboratory, but the media may be reusable. Includes **cryptographic erase**, which destroys the key so that encrypted data is useless.
- **Destroy** - melt or incinerate. The media can never be used again. Older guides also list shredding, but NIST SP 800-88 Rev. 2 now advises against it for all but the least sensitive data.

Two facts that decide questions. **Degaussing** uses a strong magnetic field, so it does nothing to solid-state drives, which are not magnetic. And for SSDs, simple overwriting may miss hidden areas, so use the drive's own sanitize command, cryptographic erase or destruction. If an outside company does it, get a *certificate of destruction*.

Decommissioning is more than the disk: remove DNS records, firewall rules, accounts, certificates and licenses. A DNS name left pointing at a cloud address you gave up can be claimed by someone else.

**[📖 NIST SP 800-88 Rev. 2, Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final)** - clear, purge and destroy

---

## 4.3 Vulnerability management

A loop, not a project. CompTIA's steps are identification, prioritization, remediation, verification and reporting.

### Identify

- **Scanning** - tools compare systems with known flaws. A *credentialed* scan logs in and sees missing patches accurately. A *non-credentialed* scan sees what an outsider sees.
- **IP address management (IPAM)** - tracks which addresses are used and by what. An address in use that is missing from the records is an unmanaged device.
- **Cloud security posture management (CSPM)** - checks cloud settings all the time, such as public storage or logging turned off. A normal scanner looks for missing patches and will not notice these.
- **Source code review** - finds flaws in your own software, by people or tools.

Choose by what you need to find: *unpatched server*, scanner; *public bucket*, CSPM; *flaw in our own app*, code review; *unknown device*, IPAM.

### Prioritize

Use **severity assessment** (CVSS) first, then context: exploited now, reachable, important, already protected? **Penetration test report review** adds proof. A scanner says "might be possible". A test report says "we did it, and here is how far we got", including small flaws that are serious when chained together.

**Worked example.** Three findings, and time for one today.

| Finding | CVSS | Context |
|---------|------|---------|
| A | 9.8 | Lab machine with no network route in |
| B | 7.5 | Public VPN gateway, listed as exploited in the wild |
| C | 8.1 | Internal HR server, no known exploit |

Fix B. It has the lowest score and the highest real risk, because attackers can reach it and are using it now. Sorting by score alone would have sent you to an isolated lab machine.

### Remediate

Patch where possible. Otherwise use a compensating control (isolate it, turn off the feature, add a WAF rule), or have the risk owner formally accept an exception with an end date. Patches go through change management; an emergency has a fast route, not no route.

### Verify

**Scan again.** A patch may have failed, or need a restart that never happened. Until you have checked, it is not fixed. "The patch was deployed last night. What next?" is verification.

### Report

- **Internal:** managers need trends and overdue items; technical teams need details.
- **External:** **bounty programs** pay researchers who report flaws. **Responsible disclosure policies** tell anyone who finds a flaw how to report it, what testing is allowed, and how long before it becomes public.

A disclosure policy does not have to pay. A bounty does.

**[📖 NIST SP 800-40 Rev. 4, Patch Management](https://csrc.nist.gov/pubs/sp/800/40/r4/final)** - planning and verifying patches

---

## 4.4 Alerting and monitoring

### What to monitor

- **Systems:** CPU, disk, sign-ins, running services.
- **Applications:** errors, response times, failed logins.
- **Infrastructure:** routers, firewalls, cloud services, power.

Start by knowing what *normal* looks like. Without a baseline you cannot call anything unusual.

### Activities

| Activity | What it means | Why it matters |
|----------|---------------|----------------|
| **Log aggregation** | Collect logs in one place | You can connect events, and an attacker who wipes one server cannot wipe the copies |
| **Alerting** | Tell someone when something matters | Logs nobody reads stop nothing |
| **Alert tuning** | Adjust rules to cut noise | Too many false alarms and people stop looking |
| **Scanning** | Check regularly for weaknesses | Things change between audits |
| **Archiving** | Store old logs cheaply | Investigations and laws may need them years later |
| **Reporting** | Summaries for people who decide | Shows trends and gaps |

**Alert outcomes:** a *false positive* is an alarm with no attack. A *false negative* is an attack with no alarm, and it is the dangerous one. Tuning trades one for the other, so narrow a rule rather than turning it off. If backups trigger an alert every night at 02:00, exclude that server *at that time for that activity*, not that server altogether.

**Automated alerts** can also act, for example by opening a ticket. **Dashboards** show the state at a glance.

### Tools

- **Security information and event management (SIEM)** - gathers logs from everywhere, correlates them, alerts and keeps them for searching. It sees only what you send it.
- **Orchestration (SOAR)** - runs the response steps: look up the address, open a ticket, disable the account. SIEM notices, SOAR acts.
- **Benchmark** - a published secure configuration to compare yourself with.
- **Agent** - software on each machine. Gives detail and works off the network, but must be installed and updated.
- **Agentless monitoring** - reads over the network or through an API. Easy to start, less detail, and blind when the machine is unreachable.
- **Vulnerability scanner** - finds weaknesses. It does not notice attacks.
- **Packet analyzer** - captures whole packets, so you see content as well as who spoke to whom. Detailed, large, and limited by encryption.
- **Network management system** - watches whether devices are up and how busy they are.

**Antivirus** and **DLP** are on CompTIA's list as well, because their alerts belong in the SIEM.

**Port mirroring** copies traffic from one switch port to another, so a sensor can watch without being in the path. A busy switch may drop mirrored packets; a dedicated network tap does not.

### Protocols

| Protocol | Carries | Good for | Note |
|----------|---------|----------|------|
| **NetFlow** | Summaries of conversations: who, when, how much | Spotting large transfers and odd connections | No content |
| **Simple Network Management Protocol (SNMP)** | Device status and alerts (*traps*) | Router and switch health | Use version 3; versions 1 and 2c send the password in clear text. UDP 161, traps UDP 162 |
| **syslog** | Log messages | Sending logs to a collector | UDP 514 is traditional and unprotected; TLS uses TCP 6514 |
| **Security Content Automation Protocol (SCAP)** | Standard formats for checks and results | Automated compliance and vulnerability checks | Lets different tools share the same definitions |

Syslog severity runs from 0 (emergency) to 7 (debug), so a *lower* number is *more* serious.

**NetFlow or packet capture?** To learn *how much* data went to a strange address last month, NetFlow is enough and small enough to keep. To learn *what* was in it, you need packets, and only if you were capturing at the time.

**[📖 NIST SP 800-92, Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)** - collecting, protecting and keeping logs
**[📖 NIST SCAP project](https://csrc.nist.gov/projects/security-content-automation-protocol)** - what the standard covers

---

## 4.5 Identity and access management

### Joining, moving, leaving

- **Provisioning** - creating accounts with the right access on day one, normally from a role.
- **Deprovisioning** - removing access at once when someone leaves. Disable first, delete later, so that files and audit history survive.
- **Identity proofing** - checking that a person is who they claim *before* giving them an account, such as with an ID document. Authentication comes afterwards, every day.
- **Permission assignment** - give permissions to groups or roles, not to individuals, and think about what each one allows in combination.
- **Access review** - managers confirm regularly that people still need what they have. Finds privilege creep and forgotten accounts.

Help desk password resets need identity proofing too. Attackers phone the help desk, pretend to be an employee and ask for a new MFA device.

### Account types

| Type | Use | Care needed |
|------|-----|-------------|
| **User** | Daily work | No admin rights |
| **Privileged, global** | Administers the whole organization | Very few; strongest MFA; used only when needed |
| **Privileged, local** | Administers one machine | Different password on each machine, or one theft opens all |
| **Service** | Used by programs | No interactive login; managed or rotated password |
| **Third-party** | Vendors and partners | Expiry date, limited scope, monitored |
| **Emergency access** | When normal sign-in fails ("break glass") | Stored safely, tested, alert on every use |

### Single sign-on and federation

**Single sign-on (SSO)** means signing in once for many applications. Fewer passwords and one place to cut access, but also one place to attack. **Federation** extends that trust between organizations: a partner's staff use their own company's login to reach your portal.

| Standard | Purpose | Recognize it by |
|----------|---------|-----------------|
| **Security Assertion Markup Language (SAML)** | Passes sign-in results (*assertions*) from an identity provider to a service | XML, enterprise web apps |
| **Lightweight Directory Access Protocol (LDAP)** | Looks up users and groups in a directory | Directory; use LDAPS or StartTLS |
| **Open authorization (OAuth)** | Lets an app act for you without getting your password | "Allow this app to read your calendar?" Access tokens |

Strictly, OAuth 2.0 is about *authorization*. OpenID Connect adds sign-in on top of it. CompTIA lists OAuth under SSO without naming OpenID Connect, so know both roles and read the wording.

Malicious OAuth consent is a real attack: the user approves a harmful app, which then keeps its access even after a password change. Revoke the grant.

### Multifactor authentication

Factors must be of *different kinds*: something you know, something you have, something you are. A password plus a PIN is two of the same kind, so it is not MFA.

| Method | Kind | Strength |
|--------|------|----------|
| **Hard token** | Have | Strong. FIDO2 security keys resist phishing; code-generating tokens do not |
| **Soft token** | Have | Good. An authenticator app on a phone |
| **Biometrics** | Are | Convenient. You cannot change a fingerprint if it is stolen |
| **One-time password (OTP)** | Have | Codes can be phished in real time. SMS is weaker still because of SIM swaps |
| **Backup code** | Have | For lost devices. Store offline; each works once |

For biometrics, a *false acceptance* lets the wrong person in (a security problem) and a *false rejection* keeps the right person out (an annoyance). Making it stricter lowers the first and raises the second.

### Access control models

| Model | Who or what decides | Example |
|-------|---------------------|---------|
| **Role-based** | Your job role | Nurses can open patient charts |
| **Rule-based** | A general rule applied to everyone | The firewall blocks this port |
| **Time-based** | The clock | Contractors, 09:00 to 17:00 only |
| **Mandatory (MAC)** | System-enforced labels and clearances; users cannot change them | Military systems, SELinux |
| **Discretionary (DAC)** | The owner of the resource | You share your own document |
| **Just-in-time** | Temporary approval when needed | Admin rights for one hour, then gone |

**Role or rule?** If it depends on your job, role-based. If it applies to everyone the same way, rule-based. **Mandatory or discretionary?** If the owner can share the file, discretionary.

Just-in-time access is powerful because an account with no standing rights is worth little to a thief.

### Access management

**Authentication** confirms the identity and **policies** decide the rest. Logical or technical policies are enforced by systems, such as "block sign-in from unmanaged devices". Administrative or business policies are written rules, such as "managers approve access requests in writing".

### Passwords, passwordless and passkeys

- **Passkey** - a key pair made for one website. The private key never goes to the site, and the browser will not use it on a fake site. That makes it phishing-resistant.
- **Passwordless** - signing in with no password at all, for example with a passkey, a security key or a smart card.
- **Password manager** - creates and stores a different long password for every site. Protect it with a strong main password and MFA.

CompTIA's list of best practices covers length, complexity, reuse, expiration, age, compromised credential monitoring, account auditing and policy reports. Here the older habits and current NIST guidance differ, so know both.

| Topic | Traditional policy | NIST SP 800-63B-4 (2025) |
|-------|--------------------|--------------------------|
| **Length** | Often 8 | At least 15 if the password is the only factor; at least 8 when used with MFA |
| **Complexity** | Upper, lower, number, symbol | Do not require mixtures of character types |
| **Expiration** | Every 60 or 90 days | Do not force regular changes; change when there is evidence of compromise |
| **Reuse** | Keep a history | Use blocklists of common and leaked passwords |

*Why the change?* Forced changes lead to `Summer2026!` and then `Autumn2026!`. Length does far more than one exclamation mark. If a question says "according to current NIST guidance", use the right-hand column. If it describes a company policy and asks which setting enforces it, answer with the setting:

- **Minimum password age** - how long before a password may be changed again. Stops people from cycling quickly through the history back to their old favorite.
- **Maximum password age (expiration)** - when it must be changed.
- **Compromised credential monitoring** - checks for your users' passwords in leaked data.
- **Account auditing** - looks for unused accounts and passwords that never expire.
- **Policy report** - shows which accounts do not meet the policy.

**[📖 NIST SP 800-63B-4, Authentication](https://pages.nist.gov/800-63-4/sp800-63b.html)** - the password rules above
**[📖 FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/)** - how passkeys work

---

## 4.6 Automation, orchestration and AI

**Automation** does one task by itself. **Orchestration** connects many tasks and tools into a **workflow**. Both do good things faster, and mistakes faster too.

### Use cases

| Use case | Example |
|----------|---------|
| **User provisioning** | HR marks a new hire as started; accounts appear |
| **Resource provisioning** | A server is built from an approved template |
| **Desired state management** | A tool notices that a setting was changed and puts it back |
| **Anomaly detection** | Unusual download volume raises an alert |
| **Ticket management** | An alert opens a ticket with the details filled in |

Desired state management is how you answer "systems slowly drift away from the secure baseline".

### Considerations

- **Guardrails** - limits on what the automation may do: only these systems, no more than ten accounts an hour, a person approves deletions.
- **Automation logic** - is the rule right? "Disable any account with five failures" lets an attacker lock out the whole company on purpose.
- **Process engineering** - fix the process first. Automating a bad process produces bad results more quickly.
- **Complexity:** a script only one person understands is a risk.
- **Financial cost:** tools, staff and time, against time saved.
- **Process risk** - what happens if it stops, or runs twice? Is it a single point of failure?
- **Deployment:** test it, release it in stages, be able to turn it off.

The automation's own account often has wide permissions. Give it least privilege and protect its credentials as carefully as an administrator's.

### AI in operations

| Capability | What it does | Main caution |
|------------|--------------|--------------|
| **Chatbot** | Answers questions, summarizes alerts | May be confidently wrong; check before acting |
| **Predictive analysis** | Estimates what is likely next, such as which flaw will be exploited | A forecast, not a fact |
| **AI-augmented baselines** | Learns normal behavior and adapts | If an attacker is already inside, it may learn *them* as normal |
| **Agentic** | Plans and takes actions by itself | Mistakes become actions. Needs the strictest guardrails |

**Deciding how much freedom to give:** ask how bad a mistake would be, and whether it can be undone. Adding context to a ticket is safe to automate fully. Blocking one external address is fine with an expiry time. Isolating a production database at midday should wait for a person. *More damage, or harder to undo, means more human approval.*

### SecOps and CI/CD

**Continuous integration and continuous deployment (CI/CD)** builds, tests and releases code automatically. Put security checks inside it: secrets scanning, static analysis, dependency checks, signing. A failed check stops the release. The pipeline itself is a target, because whoever controls it can change your product, so protect its credentials and who may alter it. **Integrations** between tools, through APIs and webhooks, need authentication and least privilege too.

### Intended outcomes

CompTIA lists efficiency and time saving, enforcing baselines, continuous improvement, productivity, reduced downtime and increased proactivity. Match the benefit to the story: "the same settings on every server" is enforcing baselines; "problems are found before users notice" is proactivity.

---

## 4.7 Incident response

Know the phases and what belongs in each. Most questions are "what should be done *next*?"

```mermaid
flowchart LR
    P[Preparation] --> I[Identification]
    I --> V[Investigation]
    V --> C[Containment]
    C --> E[Eradication and recovery]
    E --> N[Notification and reporting]
    N --> L[Post-incident]
    L --> P
```

*CompTIA's grouping, in the order the objectives list it. Real incidents overlap: notification may have to start early, and investigation continues throughout. Negotiation is listed too, and applies only when someone is making demands.*

| Phase | What happens |
|-------|--------------|
| **Preparation** | Training, testing, tabletop exercises, playbooks, simulations, roles |
| **Identification** | Detection, internal and external advisories, threat hunting |
| **Investigation** | Digital forensics, chain of custody, e-discovery, preservation |
| **Containment** | Quarantine and isolation |
| **Negotiation** | Dealing with extortion demands |
| **Eradication and recovery** | Remove the cause, restore clean systems |
| **Notification and external reporting** | Stakeholders, customers, law enforcement, mandatory reports |
| **Post-incident** | Lessons learned, root cause analysis, post-incident reporting (PIR) |

Other models cut it differently. NIST's 2025 revision of its guide maps incident response to the six functions of its Cybersecurity Framework, instead of the older four-phase circle found in many books. For the exam, use CompTIA's words.

**[📖 NIST SP 800-61 Rev. 3, Incident Response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)** - the current guide, which replaced Rev. 2 in April 2025

### Preparation

- **Playbook** - the steps for one kind of incident, such as ransomware.
- **Roles:** who leads, who talks to the press, who may take a system offline. Decide before the bad day.
- **Tabletop exercise** - a discussion of "what would we do if...". Cheap, and finds gaps in the plan.
- **Incident simulation** - a hands-on exercise that feels real.

Keep contact lists somewhere that still works when email is down.

### Identification

- **Internal advisory** - a warning from your own teams or tools.
- **External advisory** - a warning from a vendor, a government agency, a customer or the police. Many companies learn of a breach this way.
- **Threat hunting** - searching for attackers nobody has alerted on, starting from a hunch such as "if they used this technique, we would see...". Hunting starts with *no* alert. That is what separates it from triage.

### Investigation

- **Digital forensics** - collecting and examining evidence so that the findings hold up.
- **Preservation** - keeping evidence unchanged. Collect the most short-lived first.
- **Chain of custody** - a record of who held the evidence, when, and what they did with it. A gap can make it useless in court.
- **E-discovery** - finding and handing over electronic records for a legal case.

**Order of volatility**, quickest to vanish first: CPU registers and cache, memory (RAM), temporary and swap files, disk, remote logs, backups and archives. Turning the machine off destroys the first two, so do not pull the plug by reflex.

### Containment

Stop the spread. **Isolate** the machine from the network but leave it powered on, so memory survives. Short-term containment buys time; long-term containment keeps the business running while you fix the cause.

**Contain or investigate first?** If harm is happening now, such as files being encrypted, contain. If you have one uncertain alert, verify first. Warning signs of a wrong answer: "reimage immediately" (destroys evidence) and "wait for the full report" (lets it spread).

### Negotiation

With ransomware, someone may have to communicate with the criminals. Decide in advance who: usually specialists, with lawyers, the insurer and law enforcement informed. Paying does not guarantee a working key or that stolen data is deleted, and paying some groups may break sanctions law. An administrator should never reply alone.

### Eradication and recovery

Remove the cause as well as the malware: patch the hole, reset credentials, delete the attacker's accounts and scheduled tasks. Then restore from a backup made *before* the break-in, and watch closely. Restoring without closing the hole means doing it again next week.

### Notification

- **Stakeholders and customers:** clear, accurate, no guessing.
- **Law enforcement:** may ask you to keep evidence or delay an announcement.
- **Mandatory reporting** - the law sets the deadline. Under GDPR, a personal data breach must normally be reported to the supervisory authority within 72 hours of becoming aware of it. HIPAA requires notice to affected people without unreasonable delay and within 60 days of discovery.

Legal and communications staff decide what is said. Security supplies facts.

### Post-incident

- **Root cause analysis** - ask "why?" until you reach something you can change. "An employee clicked" is not a root cause. "One password was enough to reach the finance server" is.
- **Lessons learned** - a meeting, soon and without blame: what worked, what did not, who will fix what by when.
- **Post-incident reporting (PIR)** - the written record, including the improvements and their owners.

---

## 4.8 Data and artifacts for investigations

The question describes what you need to know and asks where to look.

### Which source answers which question?

| You want to know | Look at |
|------------------|---------|
| Who signed in, from where | **Authentication** logs |
| Who entered the server room | **Physical access** logs and **surveillance footage** |
| Who opened this file | **Logical access and accounting** logs, **audit** logs |
| What the web application did | **Application** logs |
| Errors and service starts on a server | **Server** logs |
| What ran on a laptop | **Endpoint** logs (EDR) |
| A router or phone's own events | **Device** logs |
| Which machines talked, and how much | **NetFlow or IPFIX**, **network** logs |
| Exactly what was sent | **Packet captures** |
| Who emailed or called whom | **Communication** logs |
| When and where a file or photo was made | **Metadata** |
| Was this server open to that attack last month? | **Vulnerability scans** |
| Overall picture and trend | **Dashboards**, **automated reports** |

**IP Flow Information Export (IPFIX)** is the standards-based version of NetFlow. Other **security tools**, such as the firewall, DLP and antivirus, each add a piece.

**Combine sources.** A badge record shows Kim entered the building at 08:55. An authentication log shows Kim's account signing in from abroad at 09:02. Neither record is alarming alone. Together they show that somebody else has the account.

**Time matters.** Synchronize clocks with NTP and note time zones. Two logs five minutes apart, or one in UTC and one in local time, will put events in the wrong order.

### File and log integrity

Evidence is useful only if you can show nobody changed it. Send logs to a separate system right away, store them where they cannot be edited, restrict who can delete them, and record a hash of each file. **File integrity monitoring** alerts when important files change.

### System images

- **Memory dump** - a copy of RAM. Holds running processes, network connections, keys and fileless malware. Gone when the power goes.
- **Bit-level copy** - an exact copy of a whole disk, including deleted files and empty space. Use a *write blocker*, hash the original and the copy, and work on the copy.
- **Snapshot** - a saved state of a virtual machine or volume. Quick and ideal in the cloud, where you cannot remove a disk.

An ordinary file copy is not good enough for evidence: it misses deleted data and may change the timestamps.

### Stakeholders

- **Human Resources (HR):** involved when an employee is the subject. Do not confront anyone yourself.
- **Legal:** decides on privacy, legal hold and contact with the police.
- **Accounts:** the objectives say only "accounts" here. Read it as the finance or account teams who can confirm payments and customer details.

### Log-parsing techniques

**Parsing** turns raw text into fields you can search. The usual steps: **normalize** (same field names and time zone), **filter** to the time and systems you care about, **search** with patterns such as regular expressions, **count and sort** to find the unusual, and **correlate** across sources.

**Worked example.**

```text
09:14:02Z vpn   user=asmith src=198.51.100.23 result=FAIL
09:14:05Z vpn   user=bjones src=198.51.100.23 result=FAIL
09:14:09Z vpn   user=clee   src=198.51.100.23 result=FAIL
09:14:12Z vpn   user=dpatel src=198.51.100.23 result=SUCCESS
09:21:40Z files user=dpatel action=READ path=/finance/payroll.xlsx
09:22:15Z proxy user=dpatel dest=files.example.net bytes_out=48200311
```

Group by source address: one address tried four users in ten seconds. That is password spraying, and it worked on `dpatel`. Group by user: seven minutes later the account read payroll and sent about 48 MB out. So the conclusion is a compromised account and likely data theft, not "a user forgot their password". Next steps: end the session and disable the account, preserve the logs, and tell legal, because payroll is personal data.

**[📖 NIST SP 800-86, Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final)** - collecting and examining evidence

---

## Check yourself

1. *A public storage bucket: which tool finds it?* CSPM.
2. *A patch was installed. Next?* Verify by scanning again.
3. *SPF passes for the attacker's own domain but the "From" shows yours. What catches it?* DMARC alignment.
4. *Fastest way to spoil evidence on an infected PC?* Turning it off, which loses memory.
5. *Searching for attackers with no alert?* Threat hunting.
6. *Admin rights for one hour?* Just-in-time access.
7. *How much data left, but not what?* NetFlow or IPFIX.
8. *Which MFA resists a fake login page?* Passkeys and FIDO2 security keys.
9. *Degauss an SSD?* No. It is not magnetic.

**Go deeper:** [incident response basics](../../../../learn/concepts/incident-response-basics.md), [email security](../../../../learn/concepts/email-security-spf-dkim-dmarc.md), [logging and detection](../../../../learn/concepts/logging-and-detection.md), [MFA and passkeys](../../../../learn/concepts/mfa-and-passkeys.md)

**Next:** [Domain 5, security program management](05-governance-compliance.md)
