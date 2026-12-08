---
last-updated: 2026-12-08
difficulty: intermediate
reading-time: 10 min
---

# Post-quantum migration

> **10-minute read. Read [Encryption explained](./encryption-explained.md) first, especially its [note on post-quantum cryptography](./encryption-explained.md#a-note-on-post-quantum-cryptography). [TLS and HTTPS](./tls-and-https.md) helps for the worked example.**

## The one-line answer

Post-quantum migration means finding every place you use asymmetric cryptography, moving the most exposed ones to the new NIST algorithms first, and checking that the change actually happened on real connections. The algorithms are already standardized. The hard part is the inventory and the order of work, not the maths.

## Why it matters

A large enough quantum computer would break RSA and elliptic-curve cryptography, the asymmetric half of most systems. Symmetric encryption such as AES-256 is not the problem. The full background is in [Encryption explained](./encryption-explained.md#a-note-on-post-quantum-cryptography); this page is about what to do.

The reason not to wait is **harvest now, decrypt later**: an attacker can record encrypted traffic today and keep it until they can break the key exchange. Anything that must stay secret for years is already at risk if it crosses the network under a classic key exchange.

## Build a cryptographic inventory

You cannot migrate what you have not found. A cryptographic inventory is a list of every place a system uses asymmetric crypto, with enough detail to decide what to change and who must change it. Start with these rows and add your own.

| Where asymmetric crypto is used | What to record | Who can change it |
|---|---|---|
| TLS endpoints (public sites, APIs, load balancers, internal service-to-service calls) | Hostname or service, TLS library and version, key exchange groups offered and negotiated, certificate key type, which clients connect | The team that owns the service, the platform or load balancer team, and the vendor for managed endpoints |
| Code and artifact signing (container images, packages, firmware, release binaries) | What is signed, signing algorithm and key type, where the signing key lives, how long a signature must stay trusted, which verifiers check it | The release or build team, plus every team running a verifier |
| Certificates and PKI (internal CAs, device and user certificates, mTLS) | CA hierarchy, key types at each level, certificate lifetimes, issuance tooling, relying parties that must accept a new algorithm | The PKI owner, and the vendors of devices that store or validate certificates |
| SSH and VPN (admin access, site-to-site tunnels, remote access) | Product and version, key exchange and host key algorithms, where configuration is managed | Infrastructure and network teams, and the VPN vendor |
| Data protected by wrapped keys or long-lived archives (backups, envelope-encrypted stores, records kept for legal reasons) | How keys are wrapped or exchanged, how long the data must stay confidential, whether it was ever sent over a classic key exchange | Data owners, the key management team, and the backup team |
| Third-party and SaaS connections | Which provider, what they document about post-quantum support, contract or renewal date | Procurement and the vendor; you can only ask |

A few habits make the inventory useful:

- **Record the owner, not just the system.** A row nobody can change is a risk to accept, not a task.
- **Record how long the data matters.** The next section uses it.
- **Prefer evidence over documentation.** Logs that show the negotiated key exchange beat a design document that says what should happen.

## Decide what moves first

Sort each inventory row on two questions:

1. **How long must the data stay secret?** If it must stay confidential for many years, harvest now, decrypt later already applies to it.
2. **How hard is the system to upgrade?** A library bump in a service you deploy daily is easy. Firmware in field devices, a hardware appliance, or a partner's system is slow.

Then use this rule:

| | Easy to upgrade | Hard to upgrade |
|---|---|---|
| **Long-lived secrets** | **Move now.** Turn on hybrid key exchange where your library or provider supports it. | **Plan now.** Start the vendor conversation, budget, and replacement schedule; these take the longest. |
| **Short-lived secrets** | **Move with normal upgrades.** Take post-quantum support as it arrives in libraries and services. | **Move last**, but keep it in the inventory so it does not get forgotten. |

Two notes on the order:

- **Key exchange before signatures for data in transit.** Harvest now, decrypt later is a threat to key exchange, because recorded traffic can be decrypted later. A signature only has to be unforgeable at the moment it is checked. Signatures that must stay trusted for a long time, such as firmware or long-lived roots of trust, are the exception and belong in the "plan now" box.
- **Crypto-agility is the long-term fix.** Systems that let you change algorithms by configuration or a library upgrade, instead of a code rewrite, are cheap to move this time and the next time.

## The standards

NIST published the first three post-quantum standards on August 13, 2024:

| Standard | Algorithm | Job |
|---|---|---|
| FIPS 203 | ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism) | Key encapsulation: agreeing a shared secret, the job ECDH does in TLS today |
| FIPS 204 | ML-DSA (Module-Lattice-Based Digital Signature Algorithm) | Digital signatures |
| FIPS 205 | SLH-DSA (Stateless Hash-Based Digital Signature Algorithm) | Hash-based digital signatures, built on a different mathematical basis from ML-DSA |

**[📖 FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)** - the ML-KEM standard

**[📖 FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)** - the ML-DSA standard

**[📖 FIPS 205: Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)** - the SLH-DSA standard

**[📖 NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)** - NIST's plan for moving off quantum-vulnerable public-key algorithms, final since October 2026. Read it for the transition timeline rather than relying on a date quoted second-hand.

**Hybrid** key exchange combines a classic algorithm with a post-quantum one, so the connection stays at least as strong as today's even if one of the two turns out weaker than expected. It is how most TLS deployments are rolling out post-quantum protection.

## A worked example: hybrid TLS to AWS KMS

AWS KMS supports hybrid post-quantum TLS for API calls. Calls to KMS carry plaintext data keys and data to encrypt, so they are a good first target: the data inside those calls is often exactly what must stay secret for a long time.

**What the hybrid key exchange is.** It combines Elliptic Curve Diffie-Hellman (ECDH) with ML-KEM. The classic part keeps today's strength; the ML-KEM part adds resilience against a future quantum-capable attacker.

**How to check a real call used it.** Do not trust the client configuration alone. Open the CloudTrail entry for the KMS call and find the `tlsDetails` section. Its `keyExchange` field names the key exchange that was negotiated. For a hybrid post-quantum connection it shows a value such as `X25519MLKEM768`. A classic value, or a missing field, means that call did not use hybrid TLS.

One exception: when an AWS service calls KMS on your behalf (for example, a storage service decrypting a data key for you), `tlsDetails` is not in the log entry. The `invokedBy` field in `userIdentity` names the calling service instead. Leave those entries out when you look for clients that still need upgrading, or they will look like failures.

**What can break.** The hybrid handshake messages are larger, and the ClientHello offers new key exchange groups. Some legacy proxies or firewalls doing deep packet inspection might block the request. Test calls from each network location your clients use, and expect to work with whoever runs those inspection devices.

**What it does not change.** The hybrid suites protect data in transit only, from your client to the KMS endpoint. When KMS encrypts data under KMS keys it uses symmetric 256-bit AES-GCM, which AWS describes as already quantum resistant. So this migration is about the connection, not about re-encrypting stored data.

**[📖 AWS KMS: Using hybrid post-quantum TLS](https://docs.aws.amazon.com/kms/latest/developerguide/pqtls.html)** - supported SDKs, the CloudTrail `keyExchange` field, a CloudWatch alarm for calls without it, and the proxy caveat

## Common mistakes

- **Starting with algorithms instead of the inventory.** Picking a library before you know where asymmetric crypto lives leaves the hard-to-find systems untouched.
- **Treating "the client supports it" as "the connection uses it".** Check the negotiated key exchange in logs, as in the worked example.
- **Re-encrypting stored AES-256 data in a panic.** Symmetric encryption is not the weak point. The key exchange and signatures around it are.
- **Forgetting the network in between.** Proxies and inspection devices can block the larger handshake even when both ends support it.
- **Leaving vendors to the end.** Hard-to-upgrade systems and third parties take the longest, so the conversation should start first.

## What to look at next

- **[Encryption explained](./encryption-explained.md)** - symmetric vs asymmetric, envelope encryption and KMS
- **[TLS and HTTPS](./tls-and-https.md)** - how the TLS handshake and key exchange work
- **[Software supply chain security](./software-supply-chain-security.md)** - where code and artifact signing fits
- **[Risk management basics](./risk-management-basics.md)** - how to prioritize when you cannot fix everything at once

## Check yourself

Try these from memory first, then open each answer.

1. Why does harvest now, decrypt later make key exchange more urgent than signatures for data in transit?
    <details>
    <summary>Answer</summary>
    Recorded traffic can be decrypted later once the key exchange is broken, so the damage is done the day the traffic is captured. A signature only has to be unforgeable when it is checked, unless it must stay trusted for a long time. See: Decide what moves first.
    </details>
2. A system protects data that must stay secret for 15 years and runs on appliance firmware the vendor updates rarely. Where does it sit in the decision rule?
    <details>
    <summary>Answer</summary>
    Long-lived secrets and hard to upgrade: plan now. Start the vendor conversation and replacement schedule, because these take the longest. See: Decide what moves first.
    </details>
3. Which NIST standard covers key encapsulation, and which two cover signatures?
    <details>
    <summary>Answer</summary>
    FIPS 203 (ML-KEM) covers key encapsulation. FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) cover signatures. See: The standards.
    </details>
4. How do you confirm a call to AWS KMS used hybrid post-quantum TLS, and which entries will not show it?
    <details>
    <summary>Answer</summary>
    Check the CloudTrail entry's `tlsDetails.keyExchange` field for a hybrid value such as `X25519MLKEM768`. Calls an AWS service makes on your behalf have no `tlsDetails`; `invokedBy` names the service instead. See: A worked example.
    </details>
