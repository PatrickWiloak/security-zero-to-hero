---
last-updated: 2026-12-19
difficulty: intermediate
reading-time: 11 min
---

# DNSSEC explained

> **11-minute read. What DNSSEC does and does not protect, how the chain of trust works, and how to debug it when a domain stops resolving. For the wider picture of network controls read [Network security basics](./network-security-basics.md).**

## The one-line answer

DNSSEC (DNS Security Extensions) lets a resolver **check that a DNS answer really came from the domain's owner and was not changed on the way**. The zone owner signs its records with a private key. The resolver checks the signatures with the matching public key, and it trusts that public key because the parent zone vouches for it, all the way up to the DNS root.

What it does **not** do: it does not encrypt anything, it does not hide which names you look up, and it does not stop you from visiting a malicious site that has a valid DNS record. It protects one thing: the **integrity and origin** of DNS data.

## The problem it solves

Plain DNS was designed with no authentication. A resolver sends a question and accepts an answer that looks right. That leaves room for:

- **Cache poisoning.** A forged answer gets into a resolver's cache, and every user of that resolver is sent to the wrong address until the entry expires.
- **On-path tampering.** Someone on the network path, or an infected router, rewrites answers.
- **Rogue resolvers.** A resolver that lies, on purpose or because it was compromised.

Randomised ports and query IDs make forging harder. They do not make forging impossible, and they prove nothing about who made the answer. DNSSEC adds proof.

The defender's reason to care: a changed DNS answer can silently redirect login pages, API calls, software updates and mail. It also sits underneath other controls. [TLS](./tls-and-https.md) certificate issuance often checks DNS, and the mail controls in [SPF, DKIM and DMARC](./email-security-spf-dkim-dmarc.md) are all published as DNS records, so they are only as trustworthy as the DNS answers that carry them.

## What DNSSEC does not protect

| Question | DNSSEC answers it? |
|---|---|
| Did this record come from the zone owner? | Yes |
| Was it altered in transit? | Yes |
| Is the name provably non-existent? | Yes (signed denial of existence) |
| Can an eavesdropper read my lookups? | No. Use DoH, DoT or DoQ between client and resolver |
| Is the website safe? | No. A criminal can own a validly signed domain |
| Does the last hop (resolver to your laptop) get checked? | Only if your device validates, or you trust the resolver and the path to it |

A common mistake is to treat DNSSEC and DNS encryption as alternatives. They solve different problems and work together.

## The building blocks

DNSSEC adds new record types to a zone. You need to know five.

- **RRSIG** - a signature over a set of records (an RRset, such as all the A records for one name). It carries the signer, the algorithm and an **inception and expiry time**.
- **DNSKEY** - a public key for the zone.
- **DS** (Delegation Signer) - a hash of a child zone's key, stored in the **parent** zone. This is the link in the chain.
- **NSEC / NSEC3** - signed proof that a name does not exist, so an attacker cannot forge "no such domain".
- **CDS / CDNSKEY** - records the child publishes to ask the parent to update its DS automatically (RFC 7344, RFC 8078).

Most zones use two kinds of key:

- **Key signing key (KSK)** - signs only the DNSKEY set. Its hash is the DS record at the parent. Changing it means touching the parent.
- **Zone signing key (ZSK)** - signs everything else. Rolled more often and entirely within your own zone.

The split is operational. It lets you rotate the busy key without involving the registrar.

## How the chain of trust works

```mermaid
flowchart TB
  TA[Root trust anchor<br/>built into the validating resolver] --> ROOT[Root zone DNSKEY]
  ROOT -- DS for com --> COM[com zone DNSKEY]
  COM -- DS for example.com --> ZONE[example.com zone DNSKEY]
  ZONE -- RRSIG over the RRset --> REC[www.example.com A record]
```

*The resolver starts from the root key it already trusts. Each level proves the key of the level below with a DS record plus a signature, until the final record's signature checks out.*

A validating resolver, step by step:

1. Ask for `www.example.com` with the DNSSEC-OK flag set, so it receives the signatures too.
2. Fetch the zone's DNSKEY set and check its RRSIG.
3. Fetch the DS record from `com` and confirm it matches the hash of the `example.com` KSK.
4. Repeat upwards: the `com` keys are vouched for by a DS in the root.
5. The root key matches the **trust anchor** the resolver ships with.
6. If everything verifies, the answer is marked authenticated. If anything fails, the resolver returns **SERVFAIL** and the user sees a lookup error, not a bad answer.

That last behaviour is the important operational fact. **DNSSEC is fail-closed.** A broken signature takes the domain offline for every user behind a validating resolver. The attack protection and the outage risk are the same mechanism.

**[📖 RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)** - the threat model and terminology

**[📖 RFC 4035: Protocol Modifications for DNSSEC](https://www.rfc-editor.org/rfc/rfc4035)** - exactly how resolvers validate

## Who does what

- **Zone owner / DNS operator** signs the zone, publishes DNSKEY, and manages key rollover.
- **Registrar and registry** hold the DS record. The domain owner has to get the DS into the parent, or the chain is broken.
- **Resolver operator** turns validation on. Large public resolvers and many ISP resolvers validate. Many enterprise resolvers do not unless someone enables it.
- **Application and mail owners** can then rely on validated answers (for example for DANE, which pins TLS certificates in signed DNS records).

Two separate decisions are often confused: **signing** your own zones (protects people who query you) and **validating** answers for your users (protects your users from other people's zones). You can do either without the other. For most organisations, turning on validation at the resolver is the cheaper, lower-risk win.

## Worked example: why a signed domain went dark

A company signs `example.com` at its DNS provider. The next morning, support reports that customers on some ISPs cannot reach the site, while others can. Nothing else changed.

The pattern (works for some, fails for others) is the classic sign: **validating resolvers fail, non-validating ones do not.** Work through it as a decision table.

| Symptom from a validating resolver | Likely cause | Fix |
|---|---|---|
| SERVFAIL, tools show "no DS matching DNSKEY" | DS at the registrar does not match the KSK now in the zone (provider rotated keys, or DS was copied wrongly) | Update the DS at the registrar to match the active KSK, or remove the DS if you are abandoning DNSSEC |
| SERVFAIL, "signature expired" | Signing stopped (signer broke, or a static signed zone file was not re-signed) so RRSIGs ran past their expiry | Restart or repair signing and re-sign the zone; check the monitoring that should have caught it |
| SERVFAIL after moving DNS provider | New provider has different keys, old DS still at the parent | Plan the move: either remove the old DS before moving and wait out the DS TTL, then add the new DS once the new zone is signed, or have both providers publish each other's keys during the move (RFC 8901) so the domain stays signed |
| Names resolve but a non-existent name gives SERVFAIL | Broken NSEC or NSEC3 chain | Re-sign the zone; check provider support for the NSEC3 setup |
| Works at a public validating resolver, fails at one internal resolver | Internal resolver has a stale trust anchor, or a middlebox strips DNSSEC records | Update trust anchors; check firewalls and DNS "helpers" passing large UDP and EDNS0 responses |

Two tools do most of the work. Use a DNSSEC visualiser such as DNSViz, or run a validating query and read the status flags. A response with the `ad` (authenticated data) flag from a validating resolver means validation succeeded. Querying with checking disabled (`+cd` in dig) and getting an answer while the normal query gets SERVFAIL proves the problem is DNSSEC and not the zone data itself.

**[📖 DNSViz](https://dnsviz.net/)** - shows the chain of trust for a domain and highlights the broken link

The lesson for defenders: **the failure was an operations failure, not an attack.** Most DNSSEC outages are expired signatures, mismatched DS records and botched provider moves. Planning for these is most of the job.

## Running DNSSEC safely

**Before you sign**

- Check that your registrar and DNS provider support DNSSEC and DS updates, ideally automated through CDS/CDNSKEY.
- Lower the TTLs on DS and NS records ahead of any change, so you can roll back quickly.
- Decide who owns the signing keys. With a managed DNS provider, they usually do, which removes most key-handling risk.

**While it runs**

- **Monitor signature expiry.** Alert well before RRSIGs expire, not after. An alert on "SERVFAIL from a validating resolver for our own names" is a cheap external check that fits into [logging and detection](./logging-and-detection.md).
- **Treat key rollover as a planned change** with a calendar entry, a rollback plan and a check that the DS matches. RFC 7583 explains the timing rules for safe rollover.
- **Protect the signing key.** An attacker with a zone's signing key can issue valid forged answers. Treat it like any other high-value secret, as in [secrets management](./secrets-management.md). Managed signing and hardware-backed keys reduce the risk.
- **Pick current algorithms.** Prefer ECDSA P-256 (algorithm 13) or Ed25519 (algorithm 15). Both are RECOMMENDED for signing in the IANA DNSSEC algorithm registry (checked 2026-12-19), which since RFC 9904 (November 2025, replacing RFC 8624) is the official source for these recommendations. RSA/SHA-1 algorithms (5 and 7) are now MUST NOT for signing under RFC 9905. If your zone still uses one, plan an algorithm rollover.
- **Follow NSEC3 guidance.** RFC 9276 recommends simple parameters (zero extra iterations) because heavy settings add cost without adding protection.

**On the resolver side**

- Turn on validation on your recursive resolvers and test with a deliberately broken test domain before relying on it.
- Log validation failures. A burst of SERVFAIL for one domain tells you the domain broke, and a rare one for a domain you rely on is worth checking in case it is tampering.

**[📖 RFC 9364: DNS Security Extensions (DNSSEC)](https://www.rfc-editor.org/rfc/rfc9364)** - the current consolidated best-practice pointer to the DNSSEC specifications

**[📖 IANA: DNS Security Algorithm Numbers](https://www.iana.org/assignments/dns-sec-alg-numbers/dns-sec-alg-numbers.xhtml)** - which algorithms to sign and validate with (the source of truth since RFC 9904)

**[📖 NIST SP 800-81r3: Secure Domain Name System (DNS) Deployment Guide](https://csrc.nist.gov/pubs/sp/800/81/r3/final)** - deployment guidance for signing and validating (final March 2026, supersedes SP 800-81-2)

## Should you deploy it? A decision rule

- **Validate at your resolvers: yes, for almost everyone.** Low cost, protects users from tampered answers, and the main risk (someone else's broken zone) is theirs to fix.
- **Sign your zones: yes if** you run a managed DNS provider that automates signing and DS updates, your domain is high value (login, payments, government, mail), or a framework you follow asks for it. Some government baselines require it for their own domains.
- **Wait or think harder if** you run hand-managed zone files, your registrar cannot take DS records, or nobody owns the monitoring. An unmonitored signed zone is a future outage.

Signing is also not a replacement for other controls. Pair it with registrar account protection (lock, [MFA](./mfa-and-passkeys.md)) because an attacker who takes over the registrar can replace the DS record, and with it your whole chain of trust.

## Common misunderstandings

- **"DNSSEC encrypts DNS."** It signs. Anyone on the path can still read the queries.
- **"DNSSEC makes the site safe."** It proves the DNS data is authentic, not that the destination is trustworthy.
- **"If we sign, all our users are protected."** Only users behind validating resolvers benefit.
- **"It is set and forget."** Signatures expire by design. Without monitoring and rollover discipline it will eventually break.

## What to look at next

- **[Network security basics](./network-security-basics.md)** - where DNS fits among the other network controls
- **[TLS and HTTPS](./tls-and-https.md)** - the encryption layer that DNSSEC data can support
- **[Logging and detection](./logging-and-detection.md)** - where to send resolver and validation logs

## Check yourself

Try these from memory first, then open each answer.

1. What does DNSSEC protect, and what does it not?
    <details>
    <summary>Answer</summary>
    It protects the integrity and origin of DNS data. It does not encrypt queries, hide lookups, or tell you whether a site is safe. See: What DNSSEC does not protect.
    </details>
2. What is the job of a DS record, and where does it live?
    <details>
    <summary>Answer</summary>
    It is a hash of the child zone's key and lives in the parent zone. It links the child into the chain of trust. See: The building blocks.
    </details>
3. Why can a DNSSEC mistake take a domain offline?
    <details>
    <summary>Answer</summary>
    Validating resolvers fail closed. If a signature is expired or the DS does not match, they return SERVFAIL instead of the answer. See: How the chain of trust works.
    </details>
4. Some users cannot reach a freshly signed domain and others can. What does that suggest?
    <details>
    <summary>Answer</summary>
    Validating resolvers are rejecting it while non-validating ones are not, so check the DS record, signature expiry and the NSEC chain. See: Worked example.
    </details>
