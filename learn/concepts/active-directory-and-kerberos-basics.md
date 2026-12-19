---
last-updated: 2026-12-19
difficulty: intermediate
reading-time: 12 min
---

# Active Directory and Kerberos basics for defenders

> **12-minute read. How Active Directory and Kerberos work, which events each step leaves behind, and the handful of settings that decide whether an intruder owns your domain. Defender's view only.**

## The one-line answer

Active Directory (AD) is the directory that stores your users, computers and groups, and **domain controllers (DCs)** are the servers that answer questions about them. Kerberos is the protocol AD uses to prove who you are without sending your password around. Whoever controls a domain controller, or the secrets stored on it, controls every Windows system in the domain. That is why AD is the prize in most ransomware and intrusion cases, and why defenders need to know its moving parts.

## What lives where

| Piece | What it is | Why a defender cares |
|---|---|---|
| Domain | A boundary for accounts, policy and trust | The unit an attacker tries to take over |
| Domain controller | Server holding the AD database (`NTDS.dit`) and running the Kerberos service | Compromise here is game over. Treat it like a crown jewel |
| Forest | One or more domains sharing a schema | The real security boundary is the forest, not the domain |
| Group Policy (GPO) | Settings pushed to machines | Anyone who can edit a GPO can run code on every machine it covers |
| Service account | An account an application runs as | Often over-privileged, never expires, weak password |
| `krbtgt` | A built-in account whose key signs every Kerberos ticket | If its key is stolen, forged tickets work until it is rotated |
| Tier 0 | Assets that control identity: DCs, domain admins, the identity tooling that touches them | The set you protect hardest |

AD is also an [identity system](./iam-explained.md) like any other. The usual ideas apply: [least privilege](./least-privilege-explained.md), strong authentication and good logs. It simply has more history and more legacy defaults than a modern cloud identity provider.

## How Kerberos works, in plain English

Kerberos uses tickets instead of passwords. The domain controller plays the role of a trusted ticket office (the Key Distribution Center, KDC).

1. **You log on.** Your machine asks the KDC for a **ticket-granting ticket (TGT)**. This is the "AS" exchange. Your password-derived key proves you are you.
2. **You want a service**, say a file share. Your machine shows the TGT and asks for a **service ticket** for that service. This is the "TGS" exchange.
3. **You present the service ticket** to the file server. The server checks it using its own key and lets you in. The server never sees your password and does not need to call the DC.

```mermaid
sequenceDiagram
  participant U as User machine
  participant KDC as Domain controller (KDC)
  participant S as File server
  U->>KDC: 1. AS request (who I am)
  KDC-->>U: TGT (signed with the krbtgt key)
  U->>KDC: 2. TGS request: TGT + "I want the file server"
  KDC-->>U: Service ticket (encrypted with the file server's key)
  U->>S: 3. Present the service ticket
  S-->>U: Access granted
```

*The domain controller issues two kinds of ticket: a TGT that proves who you are, then a service ticket per service. The service ticket is encrypted with the target account's key, which matters in the attacks below.*

The protocol is specified in RFC 4120, and Microsoft's documentation covers its AD-specific behaviour.

**[📖 RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120)** - the protocol specification
**[📖 Microsoft Learn: Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)** - how Windows implements it

## Where Kerberos events show up

Each Kerberos step writes a Windows Security event on the domain controller. Logon events (4624, 4625, 4672) are written on the machine being logged on to, which may be a server or workstation and not the DC. Knowing the mapping tells you what to collect.

| Step | Event ID | What to read in it |
|---|---|---|
| TGT requested | 4768 | Account, source IP, pre-authentication type, encryption type |
| Service ticket requested | 4769 | Account, the service name (SPN), encryption type, source IP |
| Pre-authentication failed | 4771 | Bad password attempts against one or many accounts |
| Logon succeeded or failed | 4624 / 4625 (on the machine logged on to) | Logon type, source, which account |
| Special privileges assigned | 4672 (on the machine logged on to) | A privileged account just logged on to this machine |
| Directory object changed | 5136 | Who changed which AD attribute (needs directory service auditing on) |
| Group membership changed | 4728, 4732, 4756 | Someone was added to a security group |
| Directory replication access | 4662 | An object access that includes replication rights |

Windows Server's defaults do not give you all of these: Microsoft's audit policy recommendations list Kerberos, group management and directory service auditing as settings to turn on, and failure events such as 4771 need failure auditing. Event 4662 also needs an audit entry (SACL) on the domain root before replication access is logged. Turn on advanced audit policy for account logon (Kerberos success and failure), account management, directory service access and directory service changes, and send the DC logs to your [SIEM](../../resources/architecture-patterns/centralized-security-logging-siem.md). If you only forward one machine type's logs first, make it the domain controllers, then add servers and workstations for the logon events.

## The attacks defenders meet most, and how to spot them

Each of these is a technique in [MITRE ATT&CK](./mitre-attack-for-defenders.md). The goal here is to recognise the pattern in your logs and know the fix, not to reproduce the attack.

### Kerberoasting (ATT&CK T1558.003)

Any authenticated user can ask for a service ticket for any service. That ticket is encrypted with the service account's key, which comes from its password. An attacker who collects tickets can try to guess weak service-account passwords offline, where you cannot see or throttle it.

- **Detect**: one account requesting service tickets (4769) for many different SPNs in a short time, especially tickets using the older RC4 encryption type (0x17) when your environment otherwise uses AES. A decoy service account with an attractive name and an SPN that no real user should ever request is a cheap, high-signal tripwire.
- **Prevent**: use **group Managed Service Accounts (gMSA)**, whose passwords are long, random and rotated automatically. Where a normal service account is unavoidable, give it a 25-plus character random password and set the account to AES only. Microsoft is moving the platform away from RC4: Windows updates from 14 April 2026 change the domain controller default to AES only for accounts with no explicit encryption type set (KB5073381, checked 2026-12-19), so audit which services still need RC4 before your DCs take that update.

### AS-REP roasting (ATT&CK T1558.004)

Accounts with the "do not require Kerberos pre-authentication" flag let anyone request material that can be cracked offline.

- **Detect**: 4768 events with pre-authentication type 0 for accounts that should not have it.
- **Prevent**: audit for the flag and clear it. There is almost never a good reason to set it.

### DCSync (ATT&CK T1003.006)

Domain controllers replicate with each other using a directory replication service. An account holding the replication rights can ask a DC for any password hash, including `krbtgt`. No malware needs to touch the DC.

- **Detect**: event 4662 showing replication rights used by an account that is not a domain controller computer account; network traffic for directory replication from a non-DC source.
- **Prevent**: list who holds "Replicating Directory Changes" rights at the domain root and keep it to DCs and, if truly needed, a tightly controlled sync account.

### Golden and silver tickets (ATT&CK T1558.001 and T1558.002)

If an attacker holds the `krbtgt` key, they can forge TGTs for any user. A forged service ticket needs only a service account's key. A forged TGT skips the AS exchange. A forged service ticket skips the DC altogether.

- **Detect (golden)**: a service ticket request (4769) with no matching TGT request (4768) before it; tickets with unusual lifetimes; accounts that do not exist or have impossible group memberships.
- **Detect (silver)**: the DC is usually never contacted, so it usually logs nothing. Look on the target server instead: a logon (4624) for an account with no matching 4768 or 4769 on the DCs, or with an unusual lifetime or group membership.
- **Respond**: reset the `krbtgt` password **twice**, with a gap long enough for replication and for the longest ticket lifetime. One reset is not enough because AD keeps the previous password. Do this as part of a clean [identity rebuild](./backup-and-ransomware-resilience.md) after a domain compromise.

### Credential theft and lateral movement

Logging on to a machine leaves credential material in memory, and an attacker with admin rights on that machine can try to take it. The attacker then moves to the next machine using it. This is why one helpdesk workstation matters: if a domain admin ever logs on there, it becomes a path to the DC.

- **Detect**: privileged accounts logging on (4624 plus 4672) to machines outside their expected tier; one account authenticating to many hosts in minutes. [EDR](./endpoint-security-edr-xdr.md) telemetry on the process touching credential memory is the strongest signal.
- **Prevent**: tiering (below), Credential Guard, and not caching admin credentials on lower-tier machines.

## A worked example: one noisy Tuesday

An analyst sees an alert: account `svc-backup` has requested service tickets for 140 different SPNs in two minutes, all with RC4 encryption.

1. **Read the pattern.** A backup account has no reason to ask for 140 services. This matches Kerberoasting, and the `svc-backup` credentials are probably already in the attacker's hands.
2. **Find the source.** The 4769 account is the one that made the requests, so someone is using the `svc-backup` credentials. The events show the source IP of a finance workstation. Check EDR on that host for the process and the logged-on user.
3. **Contain.** Isolate the workstation. Reset `svc-backup`, which is the account the attacker is using, and disable it if nothing depends on it.
4. **Scope the exposure.** List every service account whose ticket was requested. Each one's password has to be treated as exposed if it was weak. Rotate them, starting with the privileged ones.
5. **Hunt for what came next.** Look at logons (4624) for those service accounts from new sources, and at group changes (4728, 4732, 4756).
6. **Fix the cause.** Move the accounts to gMSA, enforce AES, and add a decoy SPN for next time.

For the general procedure around steps like these, see [Incident response basics](./incident-response-basics.md).

## The controls that matter most

```mermaid
flowchart TB
  A[Tier 0: domain controllers, domain admins, identity tooling]
  B[Tier 1: servers and applications]
  C[Tier 2: user workstations and devices]
  A -. never log on with Tier 0 admin credentials .-> B
  A -. never log on with Tier 0 admin credentials .-> C
  B -. never log on with Tier 1 admin credentials .-> C
  C -. no control over .-> A
```

*In a tiered model, admin accounts stay in their own tier. A Tier 0 admin never logs on to a Tier 1 or Tier 2 machine, where the credentials could be stolen, and lower tiers have no control over Tier 0.*

In rough order of payoff:

1. **Separate admin accounts and tiering.** Domain admins use a dedicated account, only on dedicated, hardened admin machines. Microsoft's enterprise access model describes this.
2. **Shrink privileged groups.** Domain Admins, Enterprise Admins, Schema Admins and Account Operators should have few, named, reviewed members. Review them on a schedule.
3. **Fix service accounts.** gMSA first, long random passwords second, no interactive logon, no domain admin rights.
4. **Protect privileged users.** The **Protected Users** group blocks weak legacy authentication methods and credential caching for its members. Test it first, since it breaks some old apps.
5. **Use strong authentication.** Add [phishing-resistant MFA](./mfa-and-passkeys.md) for admin access, and for the cloud identity that syncs with AD.
6. **Harden and patch domain controllers.** Few roles on them, restricted network access, fast patching, and offline, tested backups of AD.
7. **Audit continuously.** Review permissions on AD objects and certificate templates, stale accounts, and unconstrained delegation. Tools such as PingCastle, Purple Knight and Microsoft Defender for Identity check for these. Run them yourself before someone else does.

**[📖 Microsoft Learn: Enterprise access model](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model)** - the modern replacement for the tier model
**[📖 Microsoft Learn: Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group)** - what it restricts and its limits
**[📖 Microsoft Learn: Group managed service accounts overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview)** - automatic password management for services
**[📖 MITRE ATT&CK: Steal or Forge Kerberos Tickets (T1558)](https://attack.mitre.org/techniques/T1558/)** - the technique family with detection guidance
**[📖 Microsoft Learn: Audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations)** - Windows defaults versus recommended audit settings
**[📖 Microsoft Support: KB5073381, Kerberos KDC usage of RC4](https://support.microsoft.com/kb/5073381)** - the 2026 RC4 default change and how to audit for it

## Common misunderstandings

- **"Kerberos is old, so it is broken."** The protocol is sound. The weak points are weak service-account passwords, over-broad rights and unprotected high-value accounts.
- **"We have a cloud identity provider, so AD does not matter."** Most hybrid estates still sync from AD, and a domain compromise often reaches the cloud tenant too.
- **"A strong domain admin password is enough."** Tickets and hashes are stolen, not guessed. Where that admin logs on matters more than the password.
- **"We will watch for it in the SIEM."** Only if the DC logs and the right audit policies are on. Check this before you need it.

## What to look at next

- **[Logging and detection](./logging-and-detection.md)** - turn the events above into alerts you can run
- **[SOC detection and response pipeline](../../resources/architecture-patterns/soc-detection-and-response-pipeline.md)** - where those alerts go
- **[Ransomware, the first hour](../../resources/playbooks/ransomware-first-hour.md)** - what to do when AD is the target
- For cloud identity, see the sibling site: <https://cloud.noblerworks.com/>

## Check yourself

Try these from memory first, then open each answer.

1. What are the two kinds of ticket in Kerberos, and who issues them?
    <details>
    <summary>Answer</summary>
    A ticket-granting ticket proves who you are, and a service ticket gives access to one service. The domain controller (the KDC) issues both. See: How Kerberos works.
    </details>
2. Why does Kerberoasting work offline, and what removes the risk?
    <details>
    <summary>Answer</summary>
    The service ticket is encrypted with a key derived from the service account's password, so an attacker can guess passwords without touching your systems. gMSA or long random passwords remove the risk. See: Kerberoasting.
    </details>
3. Why reset the krbtgt password twice?
    <details>
    <summary>Answer</summary>
    AD keeps the previous password, so tickets forged with the old key still work after one reset. Two resets, spaced for replication and ticket lifetime, invalidate them. See: Golden and silver tickets.
    </details>
4. Which logs would you forward first, and why?
    <details>
    <summary>Answer</summary>
    Domain controller security logs, because Kerberos requests, domain group changes and replication access are recorded there. Add servers and workstations later for logon events. See: Where Kerberos events show up.
    </details>
