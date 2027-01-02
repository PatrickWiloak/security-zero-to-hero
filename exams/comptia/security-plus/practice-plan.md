# CompTIA Security+ (SY0-801) Practice Plan

Six weeks, five study days a week, about 90 minutes a day: roughly 45 hours. That suits someone with some IT experience. If you are new to networking, add two weeks at the start for [network security basics](../../../learn/concepts/network-security-basics.md) and [Security from Scratch](../../../learn/security-from-scratch.md). These hours are our estimate, not CompTIA's.

> **Sitting SY0-701 (until June 11, 2027)?** Use this plan with the changes listed in [Still sitting SY0-701?](notes/06-sy0-801-changes.md#study-plan-for-sy0-701)

**How the plan is ordered:** easy points first, then vocabulary, then scenarios. You will move between domains on purpose. Coming back to a topic days later is what makes it stick.

## Each session

| Minutes | Do |
|---------|----|
| 10 | Yesterday's flashcards, and one thing you got wrong |
| 45 | Read today's section. Close it and say the main points out loud |
| 25 | Questions or a hands-on task on that topic |
| 10 | Write down what you missed and *why* |

Keep a **mistake log** with three columns: what I chose, why it was wrong, what clue I missed. In week 6 it is worth more than any book.

## Week 1: quick marks

| Day | Objectives | Task |
|-----|-----------|------|
| 1 | Setup, 1.1 | Read the [objectives PDF](https://lecbyo.files.cmp.optimizely.com/download/77f3bd3223ac11f180820e495f189928) once and mark what you already know. Sort 20 controls around you by category and type |
| 2 | 1.2 | Think of a change that went wrong at work. Which step was missing? |
| 3 | 2.1, 2.2 | Cover the actor table and rebuild it from memory |
| 4 | 5.1, 5.2 | Work out three ALE problems by hand |
| 5 | 5.6, 3.4 | Explain RTO and RPO to someone who does not work in IT. Then practice questions for 1.1, 1.2, 2.1 and 2.2 |

**Checkpoint:** you can tell policy from standard, RTO from RPO, and CVE from CVSS without thinking.

## Week 2: cryptography and AI

| Day | Objectives | Task |
|-----|-----------|------|
| 1 | 1.3, tools for each job | Learn the "you need / use / not" table |
| 2 | 1.3, PKI and certificates | Open a website's certificate in your browser. Find the issuer, the dates and the names it covers |
| 3 | 1.3, hashing and signatures | Hash a text file with `sha256sum` (or `Get-FileHash` in PowerShell), change one letter, hash it again |
| 4 | 2.6 | One example of your own for each of the 13 AI terms |
| 5 | Review | Practice questions for 1.3 and 2.6. Update the mistake log |

**Checkpoint:** you can say which key signs, which key verifies, and how poisoning differs from evasion.

## Week 3: threats, data and vendors

| Day | Objectives | Task |
|-----|-----------|------|
| 1 | 2.3 | Take one category a minute: name an example and a defense |
| 2 | 2.4 | For each weakness, say cause and fix in one sentence |
| 3 | 3.3 | Match roles to people in your own organization |
| 4 | 5.3, 5.4 | Match the seven agreement types to one-line stories |
| 5 | 5.5, review | Practice questions for 2.3, 2.4, 3.3 and Domain 5 |

**Checkpoint:** 70% or more on those questions.

## Week 4: architecture and indicators

| Day | Objectives | Task |
|-----|-----------|------|
| 1 | 3.1 | For each model, one strength and one weakness |
| 2 | 3.2 | Draw a small network: internet, screened subnet, users, servers, management. Place a WAF, an IPS and a jump server |
| 3 | 2.5, malware and network attacks | Cover the right-hand column and recall the clue |
| 4 | 2.5, application, credential and social attacks | Do the log-reading tasks in [Scenarios](scenarios.md) |
| 5 | Review | Practice questions for 2.5, 3.1 and 3.2 |

**Checkpoint:** you can read the directory traversal log line and say whether it worked.

## Week 5: security operations

The heaviest week. Move a day into week 6 if you need to.

| Day | Objectives | Task |
|-----|-----------|------|
| 1 | 4.1, first half: deception, endpoint, NAC, IDS and IPS | Explain when you would choose each |
| 2 | 4.1, second half: firewalls, DLP, email, application | Fix the rule-order exercise. Look up a company's SPF and DMARC records with `dig TXT example.com` and `dig TXT _dmarc.example.com` |
| 3 | 4.2, 4.3, 4.4 | Rank five findings by real risk, not by score |
| 4 | 4.5, 4.6 | Turn on a passkey for one of your own accounts and notice what you never type |
| 5 | 4.7, 4.8 | Walk through the ransomware scenario. At each step, say what comes next and why |

**Checkpoint:** you can list the incident phases, and what belongs in each.

## Week 6: practice and repair

| Day | Task |
|-----|------|
| 1 | Full SY0-801 practice exam, timed, no notes |
| 2 | Review *every* answer, including the right ones. Update the mistake log |
| 3 | Reread only the sections behind your mistakes. Do the performance-based style tasks |
| 4 | Second full practice exam, with different questions |
| 5 | Read the [fact sheet](fact-sheet.md) and the mistake log. Stop early |

**Book the exam** when you have scored 80% twice on exams you had not seen, with no domain under 70%. If you are at 70 to 79%, take one more week on your two weakest domains. Below that, go back to the notes and not to more practice tests.

## Shorter and longer versions

- **Two or three weeks, with experience:** start with a practice exam. Study only the domains where you score under 75%, plus 2.6, 4.6 and 5.3, which experienced people most often have gaps in.
- **Twelve weeks, a few hours a week:** give each week above two weeks, and do flashcards daily so that early topics do not fade.

## If you fall behind

Keep these: 1.1, 1.3, 2.5, 4.1, 4.5, 4.7, 5.2. Shorten these: 3.1, 4.2, 5.4, 5.5. Every objective can appear, so shorten and do not skip.

## Free practice material

- [Practice questions](../../../resources/practice-questions/comptia-security-plus.md) - 46 original questions
- [Flashcards](flashcards.csv) - generated from these notes
- [Harden a Linux server](../../../resources/hands-on-projects/harden-a-linux-server.md) - objectives 4.1 and 3.2
- [Centralized logging and alerting](../../../resources/hands-on-projects/centralized-logging-and-alerting.md) - objectives 4.4 and 4.8
- [Ransomware, the first hour](../../../resources/playbooks/ransomware-first-hour.md) - objective 4.7
- [Phishing report triage](../../../resources/playbooks/phishing-report-triage.md) - objectives 2.5 and 4.7
