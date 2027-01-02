---
last-updated: 2027-01-01
applies-to: SY0-801 (Security+ V8), objectives document version 2.0
difficulty: beginner
reading-time: 30 min
---

# Domain 1: General Security Concepts (16%)

Three objectives, and the friendliest marks on the exam. Almost everything here is vocabulary that the other four domains reuse, so learn it properly once and it pays four more times.

| Objective | Verb CompTIA uses | Effort | Advice |
|-----------|-------------------|--------|--------|
| 1.1 Security concepts and controls | Explain | Low | Do this first. Sort twenty controls by category and type until it is automatic |
| 1.2 Change management | Given a scenario, demonstrate the impact | Low | Second. Know which step was missed and what broke because of it |
| 1.3 Cryptographic solutions | Explain the importance | Medium | Last. Learn what each tool is *for*; skip the mathematics |

**Skim:** cipher block modes, the internal steps of AES, exact output sizes of every hash. The objective says "explain the importance of using appropriate" cryptography, so the questions are about choosing the right tool, not about how it works inside.

---

## 1.1 Security concepts and controls

### The CIA triad

Every security control protects at least one of three properties. When a question asks "which principle is affected?", ask what the attacker actually achieved.

- **Confidentiality** - only authorized people and systems can read the data. Broken by leaks, sniffing and stolen laptops; protected by encryption, access control and classification.
- **Integrity** - data has not been changed without authorization, and you can tell if it has. Broken by tampering; protected by hashing, digital signatures and version control.
- **Availability** - systems and data are there when authorized users need them. Broken by DDoS, hardware failure and ransomware; protected by redundancy, backups and capacity planning.

One incident can hit more than one. Ransomware that encrypts files breaks availability. If the gang also copied the files and threatens to publish them, confidentiality is broken too. Read what the scenario says happened, not what the malware family usually does.

**Example:** a hospital nurse opens the wrong patient's record (confidentiality), a bug saves the wrong blood type (integrity), and then the records system goes down for an hour (availability). Three separate problems, three different fixes.

### AAA: authentication, authorization, accounting

These happen in order, and mixing up the first two is a classic wrong answer.

1. **Authentication** proves who you are: a password, a passkey, a certificate.
2. **Authorization** decides what you may do: read this folder, not that one.
3. **Accounting** records what you did: the log entry with your name, the time and the action.

If someone signs in correctly and is then refused a file, authentication worked and authorization said no. If an investigator cannot tell who deleted a record, accounting failed. Shared accounts destroy accounting, because the log can only say "admin did it".

**Non-repudiation** means a person cannot credibly deny an action. It needs something only that person could have produced. A digital signature made with a private key that only Dana holds gives non-repudiation. A shared password does not, and neither does a plain hash, because anyone can compute a hash.

### Zero Trust principles

Traditional networks trusted anything inside the firewall. That fails the day one laptop inside is compromised. Zero Trust removes trust based on location:

- **Never trust, always verify.** Being on the office network proves nothing.
- **Assume breach.** Design as if an attacker already has one machine, and limit what that machine can reach.
- **Verify explicitly, per request.** Check the user, the device's health and the context each time, not once at the door.
- **Least privilege.** Grant only what the request needs.

NIST describes the moving parts as a *policy engine* that decides, a *policy administrator* that carries out the decision, and a *policy enforcement point* that sits in the traffic path and allows or blocks. Objective 3.2 asks you to apply this to real architecture, so see [3.2](03-security-architecture.md#32-managing-the-security-architecture).

**[📖 NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)** - the source for the policy engine and enforcement point terms

### Least privilege

Give each person, service and device the minimum access its job needs, for only as long as it needs it. The reason is damage control. A receptionist who clicks a bad link gives an attacker a receptionist's access. If the receptionist is also a local administrator "because the printer driver needed it once", the attacker gets that instead.

### Defense in depth

No control is perfect, so use several that fail in different ways. A phishing email might pass the mail filter, but then the user is trained to report it, the browser blocks the link, MFA stops the stolen password, EDR notices the payload and segmentation limits the spread. The layers should be *different kinds* of control. Three firewalls from the same vendor with the same rule mistake are one layer, bought three times.

### Control categories: who or what implements it

SY0-801 names four categories with paired words. Expect to see either word.

| Category | What it means | Examples |
|----------|---------------|----------|
| **Technical / logical** | Technology enforces it | Firewall, encryption, MFA, EDR, file permissions |
| **Managerial / administrative** | Management decides and documents it | Risk assessment, security policy, vendor review |
| **Physical / environmental** | You can touch it, or it protects the surroundings | Locks, fences, guards, cameras, fire suppression, cooling |
| **Operational** | People carry it out day to day | Awareness training, guard patrol procedure, log review, change reviews |

Managerial and operational are the two that get confused. Managerial is *deciding and governing*: writing the risk assessment. Operational is *people doing*: running the training the policy requires.

### Control types: what the control does

| Type | Purpose | Examples |
|------|---------|----------|
| **Preventive** | Stops it happening | Locked door, firewall rule, least privilege |
| **Deterring** | Makes an attacker think twice | Warning sign, visible camera, login banner |
| **Detective** | Notices it during or after | IDS, log review, motion sensor |
| **Corrective** | Repairs the damage or removes the cause | Restore from backup, patch, quarantine a file |
| **Compensating** | Stands in when the preferred control is not possible | Isolate a machine that cannot be patched |
| **Directive** | Tells people what to do | Policy, "authorized staff only" sign, training requirement |

### Classifying on both axes

The exam skill is placing one control in both tables, using what the scenario says it is doing.

| Control | Category | Type in this use |
|---------|----------|------------------|
| Firewall rule blocking inbound RDP | Technical | Preventive |
| Acceptable use policy | Managerial | Directive |
| Guard standing visibly at the entrance | Physical | Deterring, and preventive if the guard refuses entry |
| Weekly review of admin sign-ins | Operational | Detective |
| Restoring a server from backup | Technical | Corrective |
| Putting an unpatchable MRI machine on its own network segment | Technical | Compensating |

**The trap:** the same object can be different types. A camera people can see deters. A camera's recording detects. A camera never prevents, because it cannot stop anyone. If a question offers "preventive" for a camera, it is wrong. And if the scenario says "because the vendor no longer issues patches, the team instead...", the word *instead* is pointing at compensating.

---

## 1.2 Change management and its effect on security

The verb is "given a scenario, demonstrate the impact", so you will be told a story and asked what went wrong or what happens next. Most outages and many breaches are changes nobody reviewed: a firewall rule opened "for five minutes", or a patch that silently turned off logging.

### The process, and what each step prevents

```mermaid
flowchart LR
    A[Request with owner] --> B[Impact analysis]
    B --> C[Test and record results]
    C --> D[CAB approval]
    D --> E[Implement in maintenance window]
    E --> F{Works?}
    F -- yes --> G[Update diagrams, policies, version control]
    F -- no --> H[Back out or fail forward]
    H --> G
```

*A change moves from request to documentation. The step people skip is usually the one the question is about.*

- **Change advisory board (CAB)** - the group that reviews proposed changes and approves, defers or rejects them. It catches conflicts that a single team cannot see.
- **Change owner** - the one named person accountable for the change from request to close. With no owner, nobody decides when it goes wrong.
- **Stakeholders** - everyone the change affects, including users, support and the teams whose systems depend on it. Skip them and the help desk finds out from angry callers.
- **Impact analysis** - working out what the change touches, what could break and how bad that would be. It decides how much testing and approval is needed.
- **Test results** - evidence that the change worked somewhere that is not production. The CAB should see results, not a promise to test.
- **Backout plan** - the written steps to return to the previous state if the change fails. Write and test it before the change, because nobody writes good steps at 3 a.m.
- **Fail forward** - fixing a failed change with another change instead of going back. Used when going back is impossible or worse.
- **Maintenance window** - an agreed time when disruption is acceptable. Changes outside it surprise users and collide with other work.
- **Standard operating procedure (SOP)** - approved step-by-step instructions for a routine task, so it is done the same way each time and can be checked.

**Backout or fail forward?** Ask whether the old state can still be reached safely. A failed configuration push to a web server can be reversed in a minute, so back out. A database migration that already rewrote customer records, with new orders arriving since, cannot be reversed without losing those orders, so fail forward.

### Technical implications to check before approving

| Item | What goes wrong if you forget it |
|------|----------------------------------|
| **Allow lists and deny lists** | The updated program has a new file hash or path, so application control blocks it. Or an address change leaves a firewall rule pointing at a stranger |
| **Restricted activities** | Someone "just also" changes something outside the approved scope |
| **Downtime** | The service stops during payroll |
| **Service restart** | Monitoring or protection is off while the service restarts, or the service does not come back |
| **Application restart** | Users lose unsaved work and active sessions |
| **Legacy applications** | Old software relies on the protocol you are about to disable |
| **Dependencies** | You upgrade a shared library and a system you never mentioned stops working |

**Example:** a team disables TLS 1.0 on a load balancer, which is the right security change. An old warehouse scanner only speaks TLS 1.0 and shipping stops. The missed step is impact analysis, specifically dependencies and legacy applications. The answer is not "leave TLS 1.0 on for everyone": back out if shipping cannot wait, then isolate or replace the scanners and try again.

### Documentation and version control

Out-of-date documentation is a security problem. Responders plan containment from the network diagram; if the diagram is wrong, so is the containment. So the change is not finished until **diagrams**, **policies and procedures** are updated.

**Version control** keeps every version of a configuration or script with who changed it, when and why. It gives you three things: an easy backout (return to the last good version), accountability, and a way to spot changes nobody approved.

### How 1.2 is asked

| Clue in the question | Likely answer |
|----------------------|---------------|
| "The service could not be restored to its previous state" | No backout plan |
| "Another team was unaware" | Stakeholders not involved, or no CAB review |
| "An unrelated system stopped working" | Impact analysis missed a dependency |
| "Employees could not work during business hours" | Not done in a maintenance window |
| "The diagram did not show the new link" | Documentation not updated |
| "The updated program will not launch" | Allow list not updated |

---

## 1.3 Choosing the right cryptography

Start with the job, then pick the tool. This one table answers a large share of cryptography questions.

| You need | Use | Not |
|----------|-----|-----|
| To keep a lot of data secret | Symmetric encryption (AES) | Asymmetric, which is far too slow for bulk data |
| To agree a secret key with a stranger over an open network | Key exchange (ephemeral Diffie-Hellman) | Emailing the key |
| To prove a file was not changed by accident | Hash (SHA-256) | Encryption |
| To prove who sent it and that it was not changed | Digital signature | A hash alone |
| To store passwords | Salted, slow password hash (Argon2, bcrypt, PBKDF2) | Plain SHA-256, or reversible encryption |
| To prove a website is who it says | Certificate from a trusted CA | A self-signed certificate on a public site |

### Symmetric and asymmetric encryption

- **Symmetric encryption** - one shared key both encrypts and decrypts. It is fast, so it handles bulk data. The hard part is getting the key to the other side safely. AES and ChaCha20 are the current choices.
- **Asymmetric encryption** - a mathematically linked key pair, one public and one private. It is slow but solves key distribution. RSA and elliptic curve (ECC) are the common families.

Real systems use both. When your browser opens a TLS connection, the two sides use asymmetric techniques to agree a fresh symmetric key and to check the server's certificate, then switch to symmetric encryption for the traffic.

**Which key does what.** This is worth memorizing exactly:

| Goal | Sender uses | Receiver uses |
|------|-------------|---------------|
| Secrecy | The *receiver's public* key to encrypt | Their own *private* key to decrypt |
| Signature | Their own *private* key to sign | The *sender's public* key to verify |

To keep a secret for Sam, use Sam's public key, because only Sam has the matching private key. To prove a message came from you, use your private key, because only you have it.

### Algorithms and key length

You need to recognize what is current and what is broken, not how it works.

| Algorithm | Kind | Status |
|-----------|------|--------|
| AES (128, 192, 256-bit keys) | Symmetric | Current standard |
| ChaCha20 | Symmetric | Current, common in TLS and on mobile |
| 3DES | Symmetric | NIST disallowed it for encrypting new data after 2023 |
| RSA (2048-bit or longer) | Asymmetric | Current |
| ECC (ECDSA, ECDH, Ed25519) | Asymmetric | Current; much shorter keys for similar strength |
| SHA-256, SHA-3 | Hash | Current |
| SHA-1, MD5 | Hash | Broken for security: collisions are practical |

**Key length** is the number of bits in the key. Within one algorithm, longer is stronger and slower. Do not compare lengths across families: a 256-bit ECC key, a 3072-bit RSA key and a 128-bit AES key all give roughly the same strength. "The longest key wins" is only true inside one family.

*Skim:* NIST has published post-quantum standards, starting with ML-KEM (FIPS 203), because a large quantum computer could break RSA and ECC. The SY0-801 objectives do not name post-quantum cryptography. One sentence of awareness is enough; our [post-quantum migration](../../../../learn/concepts/post-quantum-migration.md) page covers the rest.

**[📖 NIST SP 800-57 Part 1, Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)** - comparable key strengths across algorithm families
**[📖 NIST on withdrawing 3DES](https://csrc.nist.gov/news/2023/nist-to-withdraw-sp-800-67-rev-2)** - the end-of-2023 cutoff

### Key exchange

**Key exchange** lets two parties agree a shared secret while an eavesdropper watches every message. Diffie-Hellman does this; ECDH is the elliptic curve version. When the keys are *ephemeral*, meaning new for each session and then thrown away, you get **perfect forward secrecy**: stealing the server's long-term private key next year does not decrypt traffic recorded today. TLS 1.3 uses ephemeral key exchange for certificate-based connections.

### Encryption levels: how much does one key cover?

The levels differ in what is protected once the system is running, which is the point of most questions.

| Level | Protects | Does not protect against |
|-------|----------|--------------------------|
| **Full disk** | Everything on a lost or stolen powered-off laptop | Anything once the user has unlocked it |
| **Partition** | One section of a disk | Data on other partitions |
| **Volume** | A logical volume, which may span disks | A user with the volume mounted |
| **File** | One file, even if copied elsewhere in encrypted form | Files you forgot to encrypt |
| **Database** | The database files and their backups | A user or application with a valid database login |
| **Record** | Individual rows or fields, such as a card number | The application that holds the field key |

**Example:** laptops are stolen from cars, so use full disk encryption. Database administrators must run the database but must not read salaries, so encrypt the salary field at record level with a key the administrators do not hold. Full disk and database encryption would both show the administrator plain text.

**Transport or communication encryption** protects data while it moves. Know which **protocol** to reach for:

| Protocol | Protects | Usual port |
|----------|----------|-----------|
| TLS | Web, mail and most application traffic | 443 for HTTPS |
| SSH / SFTP | Remote shell and file transfer | TCP 22 |
| IPsec | All traffic between networks or hosts | UDP 500 and 4500, IP protocol 50 (ESP) |

TLS 1.2 and 1.3 are acceptable. TLS 1.0 and 1.1 were formally deprecated in 2021, and every version of SSL is long dead, even though people still say "SSL certificate".

**[📖 RFC 9846, TLS 1.3](https://www.rfc-editor.org/info/rfc9846)** - the current TLS 1.3 specification (July 2026), replacing RFC 8446
**[📖 RFC 8996](https://www.rfc-editor.org/info/rfc8996)** - deprecates TLS 1.0 and 1.1

### Hashing, salting and digital signatures

A **hash** turns any input into a short fixed-length value. The same input always gives the same output, a tiny change gives a completely different one, and you cannot run it backwards. So hashes check integrity: publish the SHA-256 of a download, and users can compare.

A hash alone does not stop an attacker who can replace both the file *and* the published hash. That is why software is signed.

A **digital signature** is made by hashing the data and then signing that hash with the sender's private key. It gives integrity, authentication of the signer and non-repudiation. It does *not* give confidentiality: a signed email is still readable by everyone.

**Salting** adds a unique random value to each password before hashing. Two users who both chose `Winter2026!` then have different hashes, so an attacker cannot crack both at once or use a precomputed rainbow table. The salt does not need to be secret; it needs to be unique. Salting does not make one weak password harder to guess. That is the job of **key stretching**, which makes each guess deliberately slow, as Argon2, bcrypt and PBKDF2 do.

### Obfuscation

**Obfuscation** makes something hard to find or understand without truly encrypting it. Examples are **steganography** (hiding data inside an image), scrambled source code, data masking and tokenization. It is useful as an extra layer. On its own it is "security through obscurity": once someone knows the trick, there is no key left to protect you.

### Public key infrastructure and certificates

Public keys have one problem: how do you know this public key really belongs to your bank? **Public key infrastructure (PKI)** is the system of authorities, certificates and rules that answers that.

- **Public key** - the half of a key pair you hand to everyone. It encrypts to the owner and verifies the owner's signatures.
- **Private key** - the half you never share. If it leaks, revoke the certificate and issue a new key pair.
- **Key escrow** - a trusted party holds a copy of a key so data can be recovered if the key is lost or a court orders it. The trade-off is one more place to steal it from.
- **Certificate** - a file that binds a name to a public key and is signed by someone who checked.
- **Certificate authority (CA)** - the organization that verifies identity, then issues and signs certificates.
- **Root of trust** - the component everything else relies on, such as a root CA certificate already in your browser, or a hardware chip that checks the boot process. If it is compromised, everything above it is too.
- **Certificate signing request (CSR)** - what you generate and send to a CA. It contains your public key and identity details, signed by your private key. The private key stays with you.
- **Self-signed certificate** - signed by its own key, so nobody independent vouches for it. Fine in a lab, or internally if you distribute trust yourself; wrong for a public site.
- **Third-party certificate** - issued by an outside CA that browsers already trust. Needed for anything the public uses.
- **Wildcard certificate** - covers one level of subdomains, so `*.example.com` covers `shop.example.com` but not `a.shop.example.com` or `example.com` itself. Convenient, but one stolen key exposes every host using it.
- **Certificate revocation list (CRL)** - a list, signed by the CA, of certificates cancelled before they expired.
- **Online Certificate Status Protocol (OCSP)** - asks about one certificate instead of downloading a whole list. With *stapling*, the server fetches the signed answer and presents it, which is faster and more private.

```mermaid
flowchart TB
    R["Root CA (self-signed, kept offline)"] --> I["Intermediate CA"]
    I --> S["www.example.com certificate"]
    R -. "already in the browser's trust store" .-> B[Browser]
    S -. "presented during the TLS handshake" .-> B
```

*The browser trusts the server certificate because it can follow signatures back to a root it already trusts. The root stays offline so that losing an intermediate is survivable.*

A client checks four things: the chain leads to a trusted root, the name matches, today is between the start and end dates, and the certificate is not revoked. Match the error to the check: "not trusted" on an internal site usually means the internal root is not installed; a name mismatch means the wrong certificate is on the server.

*Current practice, useful but not listed by CompTIA:* public TLS certificate lifetimes are shrinking. The CA/Browser Forum's rules capped them at 200 days from March 15, 2026, with 100 and then 47 days to follow, so renewal has to be automated. The same rules now make OCSP optional and require CRLs. The exam objectives still list both, so learn both.

**[📖 CA/Browser Forum Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)** - certificate lifetime and revocation rules for public CAs
**[📖 RFC 5280](https://www.rfc-editor.org/info/rfc5280)** and **[📖 RFC 6960](https://www.rfc-editor.org/info/rfc6960)** - certificates and CRLs, and OCSP

### Tools

SY0-801 says only "tools". SY0-701 named the ones below, and they are still the sensible things to know.

- **Trusted Platform Module (TPM)** - a chip in a computer that stores keys bound to that machine and supports measured boot. This is what lets a laptop's disk encryption unlock only on that laptop.
- **Hardware security module (HSM)** - a hardened, tamper-resistant device that generates and uses keys for a whole organization, such as a CA or a payment system. Keys are not exported in the clear.
- **Key management system (KMS)** - software or a cloud service that creates, rotates, restricts and audits keys across many applications.
- **Secure enclave** - an isolated area of a processor that handles secrets such as fingerprints, out of reach of the main operating system.

TPM versus HSM is a favorite pair: one machine's own chip, or a shared device serving many systems.

---

## Check yourself

Cover the right-hand side and answer out loud.

1. *A user signs in but cannot open a folder. Which A?* Authorization. Authentication already succeeded.
2. *Which control type is a login banner?* Deterring. It may also be directive if it instructs users.
3. *A migration has already converted live data and the app is failing. Back out or fail forward?* Fail forward, because the old state can no longer be reached without data loss.
4. *Who can read a digitally signed but unencrypted message?* Anyone. Signing gives no confidentiality.
5. *Two users have the same password but different stored hashes. Why?* Each has its own salt.
6. *A CSR is sent to a CA. Was the private key in it?* No. Never send a private key.
7. *Administrators must not read one column of a database they manage. Which encryption level?* Record (field) level, with the key held elsewhere.

**Go deeper:** [encryption explained](../../../../learn/concepts/encryption-explained.md), [hashing and password storage](../../../../learn/concepts/hashing-and-password-storage.md), [TLS and HTTPS](../../../../learn/concepts/tls-and-https.md)

**Next:** [Domain 2, threats, vulnerabilities and attacks](02-threats-vulnerabilities.md)
