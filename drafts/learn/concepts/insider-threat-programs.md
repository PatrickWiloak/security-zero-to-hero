---
last-updated: 2026-12-27
difficulty: intermediate
reading-time: 12 min
---

# Insider threat programs

> **12-minute read. How to build a program that spots risky insider behaviour early without turning into workplace surveillance. Pairs with [Data loss prevention explained](./data-loss-prevention-explained.md) and [Incident response basics](./incident-response-basics.md).**

## The one-line answer

An insider threat program is a **cross-team process** (security, HR, legal, IT and management) that finds and reduces the risk of harm from people who already have legitimate access. It is not a monitoring tool. The tools are inputs. The program is the rules for who looks at what, what counts as a concern, who decides what happens next, and how the employee is treated while that happens.

An insider is anyone with authorised access: employees, contractors, interns, vendors, and former staff whose access was never fully removed. CISA's guidance defines insider threat as the potential for an insider to use their authorised access, wittingly or unwittingly, to harm the organisation.

**[📖 CISA: Insider Threat Mitigation Guide](https://www.cisa.gov/resources-tools/resources/insider-threat-mitigation-guide)** - CISA's guide to building a program, with a focus on a multidisciplinary team and a risk-based approach

## Three kinds of insider risk

Most pages lump these together. They need different controls, so separate them first.

| Type | What it is | Example | What helps most |
|---|---|---|---|
| **Negligent** | Careless, no bad intent | Emailing a customer list to a personal address to work from home | Clear rules, [training](./security-awareness-training.md), easy approved paths, [DLP](./data-loss-prevention-explained.md) nudges |
| **Compromised** | An outside attacker is using a real insider's account or device | A phished employee's session token is stolen | [MFA](./mfa-and-passkeys.md), [EDR](./endpoint-security-edr-xdr.md), [detection](./logging-and-detection.md) of impossible behaviour |
| **Malicious** | Deliberate harm: theft, fraud, sabotage, or leaking | A departing engineer copies source code before resigning | Least privilege, offboarding discipline, access review, targeted monitoring, HR and legal involvement |

The compromised case is not really a people problem, and it belongs in your normal detection work. A mature program still tracks it, because the first signal ("this user is doing something odd") looks the same in all three cases. The program's job is to avoid assuming which one it is.

## Why a technical-only approach fails

Buying a user behaviour analytics tool and pointing it at everyone produces alerts that nobody knows how to handle. The usual failures are:

- **No owner for the human side.** Security sees a user copying many files. Only HR knows the person was told last week their role is ending. Neither team has the full picture.
- **No legal footing.** Monitoring staff is regulated, and the rules differ by country and by state. Collecting data first and asking legal later is how programs get shut down.
- **No proportionality.** If every employee is watched equally hard, the volume is unmanageable and morale suffers. Risk should decide the depth of attention.
- **Treating concern as guilt.** An alert is a reason to look, not a finding. People who feel accused leave, or stop reporting problems.

## The program shape

```mermaid
flowchart TB
  GOV[Charter and governance<br/>legal, HR, security, privacy sign-off]
  GOV --> PREV[Prevent<br/>least privilege, offboarding, clear policy]
  GOV --> DET[Detect<br/>access, data movement and context signals]
  GOV --> RESP[Respond<br/>triage, inquiry, action, record]
  DET --> TRIAGE{Triage team<br/>security + HR + legal}
  TRIAGE -- explained or benign --> CLOSE[Close and record]
  TRIAGE -- worth a closer look --> INQ[Proportionate inquiry]
  INQ --> RESP
  RESP --> LEARN[Fix the gap that made it possible]
  LEARN --> PREV
```

*A charter sits above three activities. Detection feeds a small cross-functional triage group, and every case ends by fixing the control gap, which feeds back into prevention.*

### 1. Charter and governance

Write down, before collecting anything:

- **Scope.** Which roles, systems and data are in. Start with the crown jewels, not everyone.
- **What is monitored and what is not.** Be specific about what you collect (badge data, file access logs, email metadata) and what you do not (personal accounts, health data, union activity).
- **Who can see what.** Analysts should see pseudonymised or minimal data until a case is opened. Opening a case needs a documented reason.
- **Who is on the triage team.** At minimum security, HR and legal, with privacy and a business manager as needed.
- **Employee notice.** Staff should be told in policy and onboarding that activity on company systems is monitored and why. In many places this is a legal requirement and it also makes the program more accepted.
- **Safeguards.** Civil liberties and privacy review, records handling, and a rule that nobody is disciplined on an automated alert alone.

The US National Insider Threat Task Force (NITTF) minimum standards for government programs and the CMU SEI CERT guide are the best-known references for these basics.

**[📖 CMU SEI CERT: Common Sense Guide to Mitigating Insider Threats](https://www.sei.cmu.edu/library/common-sense-guide-to-mitigating-insider-threats-seventh-edition/)** - best-practice guide from the CERT National Insider Threat Center, with practices for HR, legal, IT and management

### 2. Prevent

Most insider harm needs access the person should not have had. Prevention is mostly ordinary hygiene, done well:

- **[Least privilege](./least-privilege-explained.md) and periodic access review.** Role changes are the weak point. People who move teams often keep the old access.
- **Separation of duties** for money movement, code release and production changes, so one person cannot do the whole thing alone.
- **A clean offboarding path.** Access removal on the last day (or earlier for involuntary exits) for every account, including SaaS apps, shared passwords, API keys and personal-device sync. See [Secrets management](./secrets-management.md) for rotating shared credentials.
- **Clear data handling rules** with an easy approved route. People who cannot get their job done legitimately will find a shortcut.
- **Pre-hire and ongoing checks** where the law allows, scaled to the sensitivity of the role.
- **A way to speak up.** A trusted channel for reporting concerns (about a colleague, or about oneself) reduces harm earlier than any tool.

### 3. Detect

Good detection mixes three kinds of signal. No single one is enough.

| Signal | Examples | Why it matters |
|---|---|---|
| **Technical** | Unusual bulk downloads, access to systems outside the person's role, use of unsanctioned cloud storage, new USB or print volume, disabled security tools, privilege changes | Shows what actually happened |
| **Contextual (from HR)** | Resignation, performance plan, role change, access to move into a competitor, disciplinary action | Tells you when a technical signal matters most |
| **Reported** | Colleague or manager concern, a hotline report | Often the earliest signal of all |

The key idea is that **context raises or lowers the priority of the technical signal**. A large export from a finance analyst on quarter-end is routine. The same export from someone who handed in notice yesterday deserves a human look.

Your [logging pipeline](./logging-and-detection.md) already holds most technical data (identity provider logs, file access, cloud audit logs, endpoint events, DLP alerts). The insider program mostly adds use cases and a different triage path, not new tools. Treat the rules like any other detection content: written, tested, tuned and owned.

### 4. Respond

Responses should be proportionate and almost always start quiet and small.

1. **Triage.** Is there an obvious innocent reason? A quick check with the person's manager often settles it.
2. **Inquiry.** If not, the triage team agrees what to look at next. Keep the circle small and the scope narrow.
3. **Preserve evidence** in a way that holds up for HR or legal action. See [Digital forensics basics](./digital-forensics-basics.md).
4. **Decide the action.** Options range from a coaching conversation, to reduced access, to formal discipline, to referral to law enforcement. HR and legal lead on the decision, security supplies facts.
5. **Record and learn.** Close the case with the reason, then fix the control that allowed it.

For a compromised-account case, switch to the normal [incident response](./incident-response-basics.md) process straight away.

## Worked example: the departing engineer

A mid-size software company runs a small program. Here is how a case moves.

1. **Context.** HR tells the triage group (under the charter, only for staff with source code access) that a senior engineer has resigned and is joining a direct competitor. Their notice period is two weeks.
2. **Prevent.** Security does not accuse anyone. It confirms the engineer's access is only what the role needs and schedules the access removal for the last day. It also reminds the manager to hold a normal exit conversation covering what must be returned.
3. **Detect.** For the notice period, a pre-agreed rule gives extra weight to this person's code repository clones, cloud storage uploads and personal email attachments.
4. **Signal.** On day six, the repository audit log shows the engineer cloned a dozen repositories they have never touched, including one outside their team.
5. **Triage.** Security, HR and legal meet. The manager says the engineer is handing over a project that spans several repositories, so most of the access is explained. One repository is not.
6. **Inquiry.** The group limits the review to that repository. They check that the clone stayed on a managed laptop and that no upload to personal storage occurred. Nothing left the device.
7. **Action.** Management has a direct conversation reminding the engineer of the confidentiality agreement. The laptop is collected on the last day and checked as standard. No discipline.
8. **Learn.** The team finds that repository read access was granted to all engineers by default. They tighten it. The next departing engineer's clone of that repository is blocked, not investigated.

Notice what did not happen: no one looked at the engineer's personal messages, no one was told beyond the triage group, and the outcome was proportionate to the evidence.

## Decision rule: how deep should you look?

Use risk, not suspicion, to decide how much attention a person or a case gets.

- **Everyone:** baseline controls (least privilege, logging, MFA, DLP for the most sensitive data). No individual attention.
- **Elevated roles** (admins, finance approvers, source code and key holders, people with bulk data access): tighter access review and more detection rules on their privileged actions.
- **Elevated moments** (resignation, termination, role change, performance action, known conflict): temporary heightened attention on the specific data they can reach.
- **An open case:** targeted, documented, time-limited review approved by the triage group.

If you cannot say why a person is being looked at in one sentence that you would be comfortable repeating to them, step back.

## Legal and privacy guardrails

These vary by place, so get advice from counsel before you start. The usual themes:

- **Notice and consent.** Employee monitoring rules differ widely between countries and US states. In the EU, data protection law (see the [GDPR guide](../../resources/compliance-guides/gdpr.md)) requires a lawful basis, proportionality and often a data protection impact assessment, and works councils may need to be consulted.
- **Data minimisation.** Collect what you need for the stated purpose, keep it only as long as needed, and restrict access.
- **Protected activity.** Do not treat whistleblowing, union activity or other legally protected conduct as a risk indicator.
- **Consistency.** Apply the same rules to executives as to junior staff. Inconsistent treatment is both unfair and legally risky.

## Where frameworks require it

- **US government and cleared contractors.** Executive Order 13587 created the NITTF, and the National Industrial Security Program rule (32 CFR Part 117) requires cleared contractors to run an insider threat program.
- **NIST SP 800-53.** Control PM-12 is the insider threat program control. See the [NIST SP 800-53 guide](../../resources/compliance-guides/nist-sp-800-53.md).
- **CMMC.** Includes personnel and awareness requirements that cover insider threat topics. See the [CMMC guide](../../resources/compliance-guides/cmmc.md).
- **ISO/IEC 27001.** Personnel controls (screening, terms of employment, offboarding, disciplinary process) are part of the Annex A set. See the [ISO 27001 guide](../../resources/compliance-guides/iso-27001.md).

**[📖 NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)** - the control catalogue, including the program management control for an insider threat program

## Measuring it

Avoid counting "insiders caught". Better measures:

- Time from a role change or exit to access removal.
- Share of privileged accounts reviewed on schedule.
- Share of triaged cases closed as explained (a high number is healthy: it means you are looking at context, not punishing noise).
- Time from signal to triage decision.
- Control fixes made as a result of cases.

Feed the results into your [risk management](./risk-management-basics.md) process so the program competes for budget on the same terms as other risks.

## Common mistakes

- **Starting with the tool.** Write the charter and the triage path first.
- **Leaving HR and legal out.** Without them you cannot act on what you find.
- **Monitoring in secret.** Hidden monitoring is often unlawful and always damaging if discovered.
- **Alert equals accusation.** Treat every alert as a question.
- **Forgetting contractors and vendors.** They often have broad access with weaker offboarding.
- **Never closing the loop.** Each case should end with a fixed control, or the same case will repeat.

## What to look at next

- **[Data loss prevention explained](./data-loss-prevention-explained.md)** - the main technical control for data leaving the business
- **[Least privilege explained](./least-privilege-explained.md)** - the prevention control with the best return
- **[Logging and detection](./logging-and-detection.md)** - where the technical signals come from
- **[Playbook: lost or stolen laptop](../../resources/playbooks/lost-or-stolen-laptop.md)** - an example of a response runbook you can model insider case handling on

## Check yourself

Try these from memory first, then open each answer.

1. What are the three types of insider risk, and which one is really a normal detection problem?
    <details>
    <summary>Answer</summary>
    Negligent, compromised and malicious. The compromised case (an outsider using a real user's account) is handled like any account compromise through detection and incident response. See: Three kinds of insider risk.
    </details>
2. Why should HR and legal be part of the program?
    <details>
    <summary>Answer</summary>
    HR holds the context that tells you when a technical signal matters, and legal sets what you may monitor and how you may act. Security alone cannot do either. See: Why a technical-only approach fails.
    </details>
3. In the departing engineer example, what was the lasting fix?
    <details>
    <summary>Answer</summary>
    Removing the default read access to all repositories, so the same behaviour was blocked in future instead of needing an investigation. See: Worked example.
    </details>
4. How should depth of monitoring be decided?
    <details>
    <summary>Answer</summary>
    By risk: baseline for everyone, more for elevated roles and moments, and targeted, approved review only for open cases. See: Decision rule.
    </details>
