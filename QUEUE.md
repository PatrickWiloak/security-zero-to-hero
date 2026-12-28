# Queue

Content work the **queue loop** builds for this site (nobler-os `scripts/loops/queue-loop.mjs`, loop `queue-z2h-security`, docs/LOOPS.md "queue"). Items are written by the **content-gaps loop** (`content-gaps-z2h-security`, since 2026-11-13) from the gap docs, TODO.md content lines, Search Console and the vendors' cert pages, already `approved` (Patrick, 2026-11-13: "auto-build, I land"). Patrick may add, edit or delete items by hand too. The loop reads this file at `origin/main` only.

**A push to this repo publishes the site**, so nothing here lands on its own: each built item waits on a local branch for Patrick.

## Format

Each item is a `## Q-NNN: title` section with these fields, then `### Spec` and `### Done when`:

- `status`: `proposed` | `approved` (the loop may build it) | `in-progress` | `done` | `failed`. The loop builds `approved` items, oldest `added` first. It writes `done` + a `result` line on its branch; `failed` (with the reason) lives in its state file (`~/.cache/loops/queue/state-security-zero-to-hero.json`). To retry, change the spec or run `node ~/coding/nobler-os/scripts/loops/queue-loop.mjs --repo security-zero-to-hero --retry Q-NNN`.
- `added`: YYYY-MM-DD. `source`: where the item came from (gap doc, TODO line, search data, vendor page). `after` (optional): items that must be landed first.
- `allow`: the backticked paths the change may touch (`*` within a folder, `**` any depth), including generated files its generators rewrite. Anything else changed fails the item. Never QUEUE.md or gate configuration.
- `### Done when`: one backticked command per line, run by the loop in the worktree; every one must exit 0. Allowed commands start with `python3 .github/scripts/check-internal-links.py`, `python3 .github/scripts/check-readme-counts.py --check`, `python3 .github/scripts/build-certs-index.py --check`, `python3 .github/scripts/build-provider-indexes.py --check`, `python3 .github/scripts/build-flashcards.py --check`, `python3 .github/scripts/build-lab-map.py --check`, `python3 .github/scripts/check-code-fences.py`, `python3 .github/scripts/check-cert-freshness.py`, `python3 .github/scripts/balance-answer-positions.py --check`, `bash .github/scripts/validate-cert-structure.sh`, `bash .github/scripts/validate-frontmatter.sh`, `grep`, `test -f`, `test ! -f` - no `;`, `&`, `|`, `<`, `>`, `$`, backticks or backslashes. The repo's full local gate (`scripts/check-ci-local.mjs`) always runs after them, and an independent reviewer must approve the diff.

The builder may read vendor docs sites (WebFetch, vendor domains only) to check exam codes and facts.

## Landing a built item

The loop commits to a local `loop/queue-<id>` branch and never pushes; the branch expires after 14 days. Read it, then land it:

```bash
git -C ~/coding/security-zero-to-hero log -p main..loop/queue-q-001
git -C ~/coding/security-zero-to-hero merge --ff-only loop/queue-q-001
ship security-zero-to-hero --no-deploy        # the push deploys the site
```

## Q-001: GHAS exam scenarios 13-16 (autofix, merge protection, delegated bypass, dismissal reasons)
- status: done
- added: 2026-11-16
- source: Search Console 28 days: /exams/github/advanced-security/scenarios, 1081 impressions, position 5.7, 0 clicks
- allow: `exams/github/advanced-security/scenarios.md`
- result: 2026-11-17 loop/queue-q-001 (not pushed) - done-when + gate passed, reviewer approved: Four in-scope scenarios in house format with correct facts that agree with the notes, answers spread C/D/A/B, and existi

### Spec
Edit `exams/github/advanced-security/scenarios.md`. The page has 12 scenarios; readers who land on it find none on Copilot Autofix, branch/ruleset enforcement of code scanning, delegated bypass for push protection, or alert dismissal reasons. Append four scenarios after Scenario 12, in exactly the existing shape (`## Scenario N: Title`, `### Scenario`, `**Question:**`, `**Options:**` A-D, `**Correct Answer:**`, `**Explanation:**`, `**Why other options are wrong:**`, `---` between them):
- `## Scenario 13: Copilot Autofix for Code Scanning` (what it suggests, that a human reviews and commits the fix, which alerts it applies to).
- `## Scenario 14: Blocking Merges on Code Scanning Results` (required code scanning results via a branch protection rule or ruleset, and the alert-severity threshold setting).
- `## Scenario 15: Delegated Bypass for Push Protection` (org setting that sends bypass requests to designated reviewers instead of letting contributors self-bypass).
- `## Scenario 16: Dismissing Code Scanning Alerts` (the dismissal reasons: false positive, used in tests, won't fix, and what each means for reporting).
Check every fact against the current GitHub Docs (docs.github.com, code security section: "About Copilot Autofix for code scanning", "About code scanning alerts" / "Triaging code scanning alerts in pull requests", "Enabling delegated bypass for push protection") and keep facts consistent with `notes/02-code-scanning-and-codeql.md` and `notes/03-secret-scanning-and-push-protection.md`. Spread the correct answers across A-D (no letter used for more than two of the four). Do not edit existing scenarios.

### Done when
- `grep -qF '## Scenario 13: Copilot Autofix for Code Scanning' exams/github/advanced-security/scenarios.md`
- `grep -qF '## Scenario 14: Blocking Merges on Code Scanning Results' exams/github/advanced-security/scenarios.md`
- `grep -qF '## Scenario 15: Delegated Bypass for Push Protection' exams/github/advanced-security/scenarios.md`
- `grep -qF '## Scenario 16: Dismissing Code Scanning Alerts' exams/github/advanced-security/scenarios.md`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-002: GHAS strategy page - which-feature decision table and where-configured table
- status: approved
- added: 2026-11-16
- source: Search Console 28 days: /exams/github/advanced-security/strategy, 784 impressions, position 6.5, 0 clicks
- allow: `exams/github/advanced-security/strategy.md`

### Spec
Edit `exams/github/advanced-security/strategy.md`. Under `## Exam Tactics`, after the `### Key Differentiators to Study` table and before `## Common Pitfalls`, add two sections:
- `### Which Feature Answers This Risk?`: a table with columns Risk | Feature | Where to look, at least 8 rows (vulnerable first-party code, committed credential, vulnerable dependency in a manifest, risky dependency introduced by a pull request, private vulnerability disclosure, org-wide alert view, enforcing features across many repos, preventing a push containing a secret). Use only feature names already used in `notes/01` to `notes/06` of this guide.
- `### Where Is It Configured?`: a table with columns Setting | Repo | Org | Enterprise, covering at least: enabling GHAS, security configurations, push protection, custom secret patterns, CodeQL default setup, Dependabot alerts, delegated bypass. Mark each cell with the level where it can be set, consistent with `notes/06-ghas-administration-and-enterprise-rollout.md` and `fact-sheet.md`; confirm against docs.github.com (code security section) and do not guess any cell you cannot confirm (write "see docs" instead).
Add one sentence to `### Alert Triage` under `## Common Pitfalls` linking to `scenarios.md`. Do not change other text.

### Done when
- `grep -qF '### Which Feature Answers This Risk?' exams/github/advanced-security/strategy.md`
- `grep -qF '### Where Is It Configured?' exams/github/advanced-security/strategy.md`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-003: Concept page - post-quantum migration (inventory, priority, hybrid TLS)
- status: done
- added: 2026-12-07
- source: docs/content-gaps-2026-11-25.md Wave 4 (`learn/concepts/post-quantum-migration.md`)
- allow: `learn/concepts/post-quantum-migration.md`, `learn/concepts/README.md`, `learn/concepts/encryption-explained.md`, `README.md`, `learn/README.md`
- result: 2026-12-08 loop/queue-q-003 (not pushed) - done-when + gate passed, reviewer approved: Every required section is there, the NIST and AWS KMS facts match the sources, the other edits are as asked, and the lin

### Spec
Create `learn/concepts/post-quantum-migration.md`, a how-to-migrate page. It does not re-explain why quantum computers threaten RSA and elliptic curves beyond two or three sentences with a link to the existing section in `encryption-explained.md`.

Covered elsewhere: learn/concepts/encryption-explained.md (a one-paragraph note: threat, the three algorithm names, hybrid TLS rollout, crypto-agility), exams/isc2/cc/notes/05-security-operations-and-incident-response.md (threat, FIPS 203/204/205, inventory and crypto agility as first steps), exams/isc2/ccsp/scenarios.md (a short Q&A with crypto inventory, crypto agility, procurement), exams/cloud-security-alliance/ccsk/notes/08-related-technologies-devsecops.md (short bullet list), exams/comptia/securityx/notes/03-security-engineering.md (ML-KEM and crypto-agility for the exam), exams/comptia/securityx/scenarios.md (one scenario on hybrid key exchange), exams/comptia/securityx/flashcards.csv (term cards), exams/isc2/sscp/notes/05-cryptography.md (terms and FIPS 203 link), exams/isc2/sscp/flashcards.csv (crypto-agility card), exams/isc2/cissp/notes/03-security-architecture-and-engineering.md (two bullets), exams/isc2/cissp/notes/09-2027-outline-changes.md (outline change and a short section), exams/isc2/cissp/README.md (outline mention), exams/isc2/cissp/practice-plan.md (study pointer), exams/isc2/cc/README.md (mention), exams/isc2/cc/fact-sheet.md (mention), exams/isc2/cc/practice-plan.md (study pointer), exams/isc2/cc/strategy.md (mention), exams/isc2/cc/flashcards.csv (crypto agility card), resources/practice-questions/comptia-securityx.md (one question), resources/practice-questions/isc2-cissp.md (one question), resources/certification-roadmap-security-engineer.md (mention)

What this page adds that those lack: one practical procedure in the learn section - what to record in a cryptographic inventory (a table), how to order the work, how to check that a real connection used hybrid key exchange, and what can break.

The page must have:
- Frontmatter like the other concept pages (`last-updated`, `difficulty`, `reading-time`) and their section shape (one-line answer, what to look at next, check yourself).
- `## Build a cryptographic inventory`: a table with columns Where asymmetric crypto is used | What to record | Who can change it, with at least five rows (TLS endpoints, code and artifact signing, certificates and PKI, SSH or VPN, data protected by wrapped keys or long-lived archives).
- `## Decide what moves first`: a decision rule based on how long the data must stay secret (harvest now, decrypt later) and how hard the system is to upgrade.
- `## The standards`: ML-KEM is FIPS 203 (key encapsulation), ML-DSA is FIPS 204 (signatures), SLH-DSA is FIPS 205 (hash-based signatures), all dated August 13, 2024. Cite https://csrc.nist.gov/pubs/fips/203/final, https://csrc.nist.gov/pubs/fips/204/final and https://csrc.nist.gov/pubs/fips/205/final. Link NIST IR 8547, the transition report, final since October 2026: https://csrc.nist.gov/pubs/ir/8547/final. Do not state deprecation or disallow years unless you have fetched them from a NIST page; that landing page shows none.
- `## A worked example: hybrid TLS to AWS KMS`, using only facts from https://docs.aws.amazon.com/kms/latest/developerguide/pqtls.html: the hybrid key exchange combines ECDH with ML-KEM; the CloudTrail `tlsDetails.keyExchange` field shows a value such as `X25519MLKEM768`; `tlsDetails` is absent when an AWS service calls KMS on your behalf; some proxies or inspecting firewalls might block the larger handshake; the hybrid suites protect data in transit only, while KMS encrypts under symmetric KMS keys with 256-bit AES-GCM.

Also:
- In `encryption-explained.md`, add one sentence at the end of the post-quantum paragraph linking the new page.
- In `learn/concepts/README.md`, add one row for the page to the Protecting data table.
- Run `python3 .github/scripts/check-readme-counts.py --fix` so the concept page counts in `README.md` and `learn/README.md` are right.

Lines this builds on:
> learn/concepts/encryption-explained.md:151: ## A note on post-quantum cryptography
> learn/concepts/encryption-explained.md:153: A large enough quantum computer would break RSA and elliptic-curve cryptography (the asymmetric half), though not AES-256. NIST published its first post-quantum standards (ML-KEM for key exchange, ML-DSA and SLH-DSA for signatures) in 2024, and browsers and cloud providers are already rolling out hybrid key exchange in TLS. The practical advice today is crypto-agility: know where you use asymmetric crypto, and use libraries and services you can upgrade, rather than hardcoding algorithms.
> learn/concepts/README.md:39: ## 🔒 Protecting data
> README.md:144: - ✅ **[35 concept pages](./learn/concepts/)** - identity and MFA, OAuth and OIDC, encryption, hashing and DLP, network, email and application security, cloud, container and Kubernetes security, threat modeling and risk, detection, EDR, incident response, ransomware resilience and supply chain
> README.md:291: - **Concept pages:** 35
> README.md:306: │   ├── concepts/         # 35 bite-size concept pages
> learn/README.md:30: - **[Concepts](./concepts/)** - 35 topic pages, 5-15 min each: identity, MFA and OAuth, least privilege and zero trust, encryption, hashing, TLS and secrets, network, email and application security, data loss prevention, cloud posture, container and Kubernetes security, threat modeling and risk management, vulnerability management, logging and detection, EDR and XDR, incident response, ransomware resilience, phishing, and supply chain security. The index also points to the cloud, data and AI concepts on the sibling sites.

### Done when
- `test -f learn/concepts/post-quantum-migration.md`
- `grep -qF '## Build a cryptographic inventory' learn/concepts/post-quantum-migration.md`
- `grep -qF '## A worked example: hybrid TLS to AWS KMS' learn/concepts/post-quantum-migration.md`
- `grep -qF 'post-quantum-migration.md' learn/concepts/README.md`
- `grep -qF 'post-quantum-migration.md' learn/concepts/encryption-explained.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-004: Email security page - read the Authentication-Results header on a real message
- status: done
- added: 2026-12-07
- source: docs/content-gaps-2026-11-25.md Wave 2 (`check-an-email-header`: `Authentication-Results` appears only in an exam-mapping line), done here as a section of the live page
- allow: `learn/concepts/email-security-spf-dkim-dmarc.md`
- result: 2026-12-09 loop/queue-q-004 (not pushed) - done-when + gate passed, reviewer approved: Section matches the spec; every field and value checked against the Microsoft Learn page, links resolve, scope limited t

### Spec
Edit `learn/concepts/email-security-spf-dkim-dmarc.md`. The page explains SPF, DKIM and DMARC and says CySA+ tests header reading, but never shows a header result to read. Add one section, `## Read the result on a message you received`, after the worked example and before `## Beyond the big three`.

Covered elsewhere: learn/concepts/email-security-spf-dkim-dmarc.md (names Return-Path, and lists header reading in the exam line), learn/concepts/phishing-and-social-engineering.md (an exam line saying CySA+ analyses headers and authentication results), exams/comptia/cysa-plus/notes/01-security-operations.md (one table row: header analysis), exams/comptia/securityx/notes/04-security-operations.md (email headers named as metadata), resources/playbooks/business-email-compromise.md (says to record headers; lists reply-to and failed authentication as signs)

What this adds that those lack: a sample header decoded field by field, and a rule for judging it.

The section must have:
- A short sample `Authentication-Results` block in a `text` fence, clearly labelled as illustrative, using only example domains.
- A table explaining `spf=`, `smtp.mailfrom`, `dkim=`, `header.d`, `dmarc=` and `header.from`, with the result values as listed on https://learn.microsoft.com/en-us/defender-office-365/message-headers-eop-mdo (cite it). Say that this page describes Microsoft 365's format, and that `compauth` is Microsoft's own composite result.
- A decision rule of three or four bullets: compare `header.from` with `smtp.mailfrom` and `header.d` (alignment, already explained on the page); `spf=pass` for an unrelated domain proves nothing about the visible sender; a DMARC pass does not make a look-alike domain or a compromised real account safe (link the existing `## What DMARC does not stop` section).
- For finding the headers in Outlook, link https://support.microsoft.com/office/cd039382-dc6e-4264-ac74-c048563d212c (the link the Microsoft Learn page gives). Do not write menu steps for any mail client unless you have fetched them from the vendor.

Do not change other text apart from `last-updated` and `reading-time` in the frontmatter.

Lines this builds on:
> learn/concepts/email-security-spf-dkim-dmarc.md:25: - **Envelope sender** (`MAIL FROM`, shown later as `Return-Path`): used by servers for bounces. Users never see it.
> learn/concepts/email-security-spf-dkim-dmarc.md:97: ## A worked example: getting example.com to p=reject
> learn/concepts/email-security-spf-dkim-dmarc.md:108: ## Beyond the big three
> learn/concepts/email-security-spf-dkim-dmarc.md:136: - **CySA+**: reading message headers: `Received` chains, `Authentication-Results`, SPF/DKIM/DMARC pass or fail, and spotting a spoofed or look-alike sender during phishing analysis.

### Done when
- `grep -qF '## Read the result on a message you received' learn/concepts/email-security-spf-dkim-dmarc.md`
- `grep -qF 'smtp.mailfrom' learn/concepts/email-security-spf-dkim-dmarc.md`
- `grep -qF 'message-headers-eop-mdo' learn/concepts/email-security-spf-dkim-dmarc.md`
- `python3 .github/scripts/check-code-fences.py`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-005: Vulnerability management page - decode a CVSS vector string field by field
- status: approved
- added: 2026-12-14
- source: docs/content-gaps-2026-11-25.md Wave 2 (`read-a-cve-record`: `CVSS:3`/`CVSS:4`/`AV:N` 0 hits in learn/), done here as a section of the live page
- allow: `learn/concepts/vulnerability-management.md`

### Spec
Edit `learn/concepts/vulnerability-management.md`. The `### CVSS: how bad could it be?` section lists the base metrics in prose but never shows a vector string, so a reader cannot read the string a scanner or NVD prints. Add one subsection, `### Reading a CVSS vector string`, after the `**[📖 FIRST: CVSS v4.0](https://www.first.org/cvss/v4.0/)**` line and before `### EPSS: how likely is it to be exploited?`.

Covered elsewhere: exams/comptia/cysa-plus/fact-sheet.md (exam cheat sheet: base metric abbreviations list and one example string with its score, no worked reading), exams/comptia/cysa-plus/notes/02-vulnerability-management.md (a Scope table row and a CVSS notes section, exam-oriented), learn/concepts/vulnerability-management.md (prose list of base metrics, no string), resources/case-study-log4shell-2021.md (links the CVE-2021-44228 NVD entry only), resources/case-study-moveit-2023.md (links the CVE-2023-34362 NVD entry only)

What this adds that those lack: on the learn page, a vector string decoded field by field, and a rule for what to do with it.

The subsection must have:
- A `text` fenced example vector, labelled as an illustration, in the CVSS v3.1 form already used in the CySA+ fact sheet: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`.
- A table with columns Field | Meaning | Value in the example, one row per metric (AV, AC, PR, UI, S, C, I, A) plus the leading version prefix. Metric names and allowed values must match the FIRST CVSS v3.1 specification, https://www.first.org/cvss/v3-1/specification-document, which the builder must fetch and cite with a link. State a numeric score for the example only if that page or the FIRST calculator page shows it; otherwise omit the score.
- One short paragraph saying a v4.0 vector starts `CVSS:4.0/` and carries different metrics than v3.1 (cite https://www.first.org/cvss/v4.0/specification-document; list only metrics the builder read there).
- A decision rule of three bullets: AV:N with PR:N and UI:N means reachable and exploitable without a user or an account, so check exposure first; a high score with AV:L or UI:R needs an attacker already on the host or a victim action, so context can lower the urgency; the vector says nothing about exploitation, so still check EPSS and KEV (link the following `### EPSS` and `### KEV` headings within the page).
Do not change other text apart from `last-updated` in the frontmatter.

Lines this builds on:
> learn/concepts/vulnerability-management.md:25: ### CVSS: how bad could it be?
> learn/concepts/vulnerability-management.md:29: - **Attack vector**: network, adjacent, local or physical. Network-reachable is worse.
> learn/concepts/vulnerability-management.md:39: **[📖 FIRST: CVSS v4.0](https://www.first.org/cvss/v4.0/)** - the specification and calculator
> learn/concepts/vulnerability-management.md:41: ### EPSS: how likely is it to be exploited?

### Done when
- `grep -qF '### Reading a CVSS vector string' learn/concepts/vulnerability-management.md`
- `grep -qF 'AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H' learn/concepts/vulnerability-management.md`
- `grep -qF 'specification-document' learn/concepts/vulnerability-management.md`
- `python3 .github/scripts/check-code-fences.py`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-006: Concept page - non-human identity as a governance job (owner, inventory, expiry)
- status: approved
- added: 2026-12-28
- source: docs/content-gaps-2026-11-25.md Wave 4 (`learn/concepts/non-human-identity.md`, lowest priority there)
- allow: `learn/concepts/non-human-identity.md`, `learn/concepts/README.md`, `learn/concepts/least-privilege-explained.md`, `README.md`, `learn/README.md`

### Spec
Create `learn/concepts/non-human-identity.md`, a how-to-govern page for service accounts, CI tokens and API keys. It must not re-explain workload identity or federation: link the `## Workload identity: the level worth reaching` section of `secrets-management.md` for that. Use no vendor-specific defaults, limits or product facts; keep it to the generic procedure.

Covered elsewhere: learn/concepts/least-privilege-explained.md (one mistakes bullet: non-human identities outnumber humans and are less reviewed), learn/concepts/iam-explained.md (a bullet defining service accounts and machine identities, and a short best-practice line), learn/concepts/secrets-management.md (the ladder of secret handling and the workload identity section: removing stored credentials), learn/concepts/mfa-and-passkeys.md (a short section: service accounts cannot do MFA, use federation and short-lived tokens), learn/concepts/zero-trust-explained.md (one table row: static keys vs workload identity), resources/service-comparison-identity-iam.md (per-cloud workload identity and service identity tables), resources/architecture-patterns/secrets-and-pki-platform.md (platform design: workload identity, an "inventory first" bullet for rotation), resources/playbooks/leaked-cloud-access-key.md (incident response for one leaked key), exams/gcp/cloud-security-engineer/notes/identity-and-access-management.md (GCP service account exam notes), exams/azure/sc-300/notes/03-workload-identities-and-apps.md (Entra workload identity exam notes), exams/cloud-security-alliance/ccsk/notes/04-identity-and-access-management.md (exam notes)

What this adds that those lack: the governance loop on the learn side. They say which credential type to prefer or how to respond to one leak; none shows how to find every non-human identity you already have, give each an owner, and retire the ones nobody owns.

The page must have:
- Frontmatter like the other concept pages (`last-updated`, `difficulty`, `reading-time`) and their section shape (one-line answer, what to look at next, check yourself).
- `## What counts as a non-human identity`: a table with columns Kind | Example | Usual credential, at least five rows (cloud service account or role, CI/CD pipeline token, API key for a third-party service, OAuth app or bot, database or service-to-service credential).
- `## Build the inventory`: a table with columns Field | Why you need it, listing at least: owner (a named person or team), purpose, where the credential is stored, what it can reach, created date, last used, expiry or rotation date.
- `## Give every identity an owner and an expiry`: a short rule set (no owner means disable after a notice period; expiry or review date set at creation; owner leaves means re-assign before off-boarding completes).
- `## Find the ones nobody owns`: a decision rule with three or four bullets on what to do with an identity that is unused, has no owner, or is over-privileged (disable first, watch for breakage, delete after a quiet period; do not delete first).
- `## What to look at next` linking secrets-management.md, least-privilege-explained.md, iam-explained.md and resources/playbooks/leaked-cloud-access-key.md.

Also:
- In `learn/concepts/least-privilege-explained.md`, add one clause to the `Ignoring non-human identities` bullet linking the new page. Change nothing else there.
- In `learn/concepts/README.md`, add one row for the page to the `## 🔐 Identity and access` table.
- Run `python3 .github/scripts/check-readme-counts.py --fix` so the concept page counts in `README.md` and `learn/README.md` are right.

Lines this builds on:
> learn/concepts/least-privilege-explained.md:128: - **Ignoring non-human identities.** Service accounts, CI tokens and API keys usually outnumber humans and are less reviewed.
> learn/concepts/iam-explained.md:39: - **Service accounts / machine identities** - workloads (a Lambda, a VM, a pod) acting on their own. Authenticate via short-lived tokens, instance roles, or service-account JSON keys.
> learn/concepts/secrets-management.md:54: ## Workload identity: the level worth reaching
> learn/concepts/README.md:29: ## 🔐 Identity and access
> learn/concepts/README.md:38: | [Zero trust explained](./zero-trust-explained.md) | Someone said "never trust, always verify" and you want specifics |
> README.md:144: - ✅ **[38 concept pages](./learn/concepts/)** - identity and MFA, OAuth and OIDC, encryption, hashing and DLP, network, email and application security, cloud, container and Kubernetes security, threat modeling and risk, detection, EDR, incident response, ransomware resilience and supply chain
> README.md:291: - **Concept pages:** 38

### Done when
- `test -f learn/concepts/non-human-identity.md`
- `grep -qF '## Build the inventory' learn/concepts/non-human-identity.md`
- `grep -qF '## Find the ones nobody owns' learn/concepts/non-human-identity.md`
- `grep -qF 'non-human-identity.md' learn/concepts/README.md`
- `grep -qF 'non-human-identity.md' learn/concepts/least-privilege-explained.md`
- `python3 .github/scripts/check-readme-counts.py --check`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`

## Q-007: TLS page - inspect a certificate yourself (openssl s_client, SANs, dates, crt.sh)
- status: approved
- added: 2026-12-28
- source: docs/content-gaps-2026-11-25.md Wave 2 (`inspect-a-tls-certificate`: `openssl s_client` 0 hits in learn/ and resources/), done here as a section of the live page
- allow: `learn/concepts/tls-and-https.md`

### Spec
Edit `learn/concepts/tls-and-https.md`. The page describes the certificate fields and says crt.sh can list issued certificates, but never shows a reader how to look at a real certificate and read the output. Add one section, `## Inspect a certificate yourself`, after `## A small concrete example` and before `## Key concepts to know`.

Covered elsewhere: learn/concepts/tls-and-https.md (a field list including Subject and SANs, a one-sentence crt.sh mention under Certificate transparency, an expired-certs pitfall and a wrong-hostname pitfall, no commands to inspect a live certificate), learn/concepts/security-headers-and-csp.md (response headers, not the certificate)
What this adds that those lack: a copy-and-run way to check a certificate's issuer, validity dates and SAN list on a host you own or a public site, and a rule for what to look at.

The section must have:
- A `bash` fenced command using `openssl s_client` with `-connect host:443` and `-servername host` against `example.com`, piped to `openssl x509` to print subject, issuer, dates and the subjectAltName extension. Before writing it, the builder must fetch and cite the OpenSSL manual pages https://docs.openssl.org/master/man1/openssl-s_client/ and https://docs.openssl.org/master/man1/openssl-x509/, and use only options those pages list. Say it is an illustration run against a site the reader may test.
- A short table, Field in the output | What to check, covering issuer, notBefore/notAfter (is it near expiry), and the SAN list (does it cover the exact hostname you use, linking the existing `### Wrong hostname` pitfall).
- Two sentences on the browser route (the lock icon, view certificate), without menu steps for any browser unless fetched from the vendor.
- A sentence on searching your own domain at https://crt.sh/ and linking the existing `### Certificate transparency` section: certificates you do not recognise are a finding to report.
- A line that a pass here proves the certificate matches the name, not that the server's TLS configuration is good (link the existing `## What "the lock icon" actually means` section).
Update `last-updated` in the frontmatter; do not change other text.

Lines this builds on:
> learn/concepts/tls-and-https.md:62: - **Subject** - the domain (or SAN list of domains)
> learn/concepts/tls-and-https.md:102: ## A small concrete example
> learn/concepts/tls-and-https.md:123: ## Key concepts to know
> learn/concepts/tls-and-https.md:139: ### Certificate transparency
> learn/concepts/tls-and-https.md:140: All public certs are logged to public CT logs. You can query them (e.g., crt.sh) to see all certs ever issued for your domain - useful for catching unauthorized issuance.
> learn/concepts/tls-and-https.md:150: ### Wrong hostname

### Done when
- `grep -qF '## Inspect a certificate yourself' learn/concepts/tls-and-https.md`
- `grep -qF 'openssl s_client' learn/concepts/tls-and-https.md`
- `grep -qF 'docs.openssl.org' learn/concepts/tls-and-https.md`
- `python3 .github/scripts/check-code-fences.py`
- `python3 .github/scripts/check-internal-links.py`
- `bash .github/scripts/validate-frontmatter.sh`
