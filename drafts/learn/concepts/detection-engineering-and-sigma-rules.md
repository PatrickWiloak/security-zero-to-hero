---
last-updated: 2026-12-20
difficulty: intermediate
reading-time: 12 min
---

# Detection engineering and Sigma rules

> **12-minute read. How a detection goes from an idea to a tested, tuned rule, and how to read and write one in Sigma. For the wider picture read [Logging and detection](./logging-and-detection.md); for the full pipeline read the [SOC detection and response pipeline](../../resources/architecture-patterns/soc-detection-and-response-pipeline.md).**

## The one-line answer

**Detection engineering** is treating detections the way engineers treat software: each rule has a purpose, a test, an owner and a review, and it is measured and improved over time. **Sigma** is an open, vendor-neutral format for writing the rule once as YAML, then converting it into the query language of your SIEM or data lake.

You need both ideas. Sigma gives you a shared way to write a rule. Detection engineering is the habit that keeps the rule useful after the first week.

## Why rules rot without engineering

A rule that fires too often gets ignored. A rule that never fires may be broken, or may be watching a log source that stopped arriving. Both look the same from the outside: quiet or noisy dashboards that nobody trusts.

Typical failures:

- **Alert fatigue.** A rule matches normal admin work, so analysts close it by reflex and miss the one real hit.
- **Silent breakage.** A log field is renamed after an agent update and the rule matches nothing for months.
- **No owner.** Nobody knows why a rule exists, so nobody dares remove or change it.
- **No link to risk.** Coverage grows by whatever is easy to write, not by what attackers actually do to your kind of organisation.

Detection engineering fixes these with a lifecycle, not with cleverer queries.

## The detection lifecycle

```mermaid
flowchart LR
  A[Idea:<br/>threat intel, incident,<br/>ATT&CK gap] --> B[Check data:<br/>is the log source<br/>collected?]
  B --> C[Write rule<br/>in Sigma]
  C --> D[Test:<br/>positive and<br/>benign samples]
  D --> E[Review and<br/>deploy]
  E --> F[Run and measure:<br/>volume, true positives]
  F --> G[Tune or retire]
  G --> C
```

*A detection starts as an idea, is checked against available data, written, tested, deployed, measured, and then tuned or retired. The loop repeats for the life of the rule.*

Walk through each step:

1. **Idea.** Good sources are your own [incidents](./incident-response-basics.md), [threat intelligence](./threat-intelligence-basics.md), and gaps you find when you map coverage to [MITRE ATT&CK](./mitre-attack-for-defenders.md). Ask: what would this behaviour look like in our logs?
2. **Check the data first.** The most common reason a detection cannot be built is that the log does not exist. Confirm the source is collected, parsed, and has the fields you need before you write anything. See [Logging and detection](./logging-and-detection.md).
3. **Write the rule.** Describe the behaviour, not one specific tool. Tools change; behaviours last longer.
4. **Test.** Run it against a sample that should match and against normal activity that should not. This is the step most teams skip.
5. **Review and deploy.** Keep rules in a repository, review changes like code, and deploy through a pipeline.
6. **Measure.** Count how often it fires, how many alerts were real, and how long triage takes.
7. **Tune or retire.** Add exclusions for known-good activity, lower or raise severity, or delete rules that no longer earn their place.

## Sigma in plain English

Sigma rules are small YAML files. The Sigma project describes the format as a generic signature format for log events: what snort is for network traffic and YARA is for files, Sigma is for logs.

The idea is separation. The **rule** says what to look for in a generic way. A **backend** converter turns it into Splunk SPL, Microsoft Sentinel KQL, Elastic queries and others. A **pipeline** maps the generic field names to the field names your environment really uses.

**[📖 SigmaHQ: Sigma rules and specification](https://github.com/SigmaHQ/sigma)** - the open rule repository and links to the format specification
**[📖 Sigma specification](https://sigmahq.io/sigma-specification/)** - the authoritative description of every field, modifier and condition

### Anatomy of a rule

Here is a small defensive example. It looks for an Office application starting a command shell, which is a classic sign of a malicious document. It is illustrative, not production-ready.

```yaml
title: Office Application Starts Command Shell
id: 00000000-0000-0000-0000-000000000000   # generate a real UUID
status: experimental
description: Detects Word, Excel or PowerPoint launching cmd.exe or PowerShell
references:
  - https://attack.mitre.org/techniques/T1204/002/
author: Your team
date: 2026-12-20
tags:
  - attack.execution
  - attack.t1204.002
logsource:
  category: process_creation
  product: windows
detection:
  selection_parent:
    ParentImage|endswith:
      - '\WINWORD.EXE'
      - '\EXCEL.EXE'
      - '\POWERPNT.EXE'
  selection_child:
    Image|endswith:
      - '\cmd.exe'
      - '\powershell.exe'
  filter_known_good:
    CommandLine|contains: 'approved-macro-tool'
  condition: selection_parent and selection_child and not filter_known_good
falsepositives:
  - Legitimate macros in finance workbooks
level: medium
```

What each part does:

| Field | Purpose |
|---|---|
| `title`, `description` | What the rule is for, in words a tired analyst can read at 3 a.m. |
| `id` | A stable UUID, so a rule can be tracked, referenced and updated across systems |
| `status` | Maturity: for example `experimental`, `test`, `stable`, `deprecated` |
| `tags` | Links to ATT&CK tactics and techniques, which powers coverage maps |
| `logsource` | Which kind of log the rule runs on: a `category` (such as process creation), a `product` (such as Windows) and optionally a `service` |
| `detection` | The matching logic: named searches plus a `condition` that combines them |
| `falsepositives` | An honest list of benign things that will match |
| `level` | Suggested severity, from informational to critical |

### Selections, modifiers and conditions

Inside `detection`, each named block (the example has `selection_parent`, `selection_child` and `filter_known_good`) is a set of field tests.

- Fields in one block are combined with **AND**.
- A list of values for one field is combined with **OR**.
- **Modifiers** after a pipe change how a value matches: `contains`, `startswith`, `endswith`, `all`, `re` and others. `endswith` on an image path is safer than matching the full path, because install locations vary.
- The `condition` combines blocks with `and`, `or`, `not` and grouping. A `filter` block excluded with `not` is the clean way to record a known-good exception in the rule itself.

### From rule to query

You rarely run Sigma directly. A converter does the work. The Sigma project's tooling is **pySigma** with the **sigma-cli** command line, plus backend plugins per platform and **processing pipelines** that rename fields.

```mermaid
flowchart TB
  R[Sigma rule<br/>generic YAML] --> C[sigma-cli + pySigma]
  P[Processing pipeline:<br/>field and log source mapping] --> C
  C --> S1[Splunk SPL]
  C --> S2[Sentinel KQL]
  C --> S3[Elastic query]
  C --> S4[Other backends]
```

*One rule is converted into several query languages. The pipeline is the part that maps generic names such as `Image` to the fields your own data actually has.*

The pipeline is where most real-world effort goes. A rule written for one log schema silently matches nothing if your data uses different field names. Always test the converted query against real data.

## What a good test looks like

A rule you have never seen fire is a guess. Before deploying, build three small test sets:

- **Positive.** Events that should match. Safe ways to get them: your own incident data, public sample datasets, or an approved test in a lab or with your [purple team](./red-team-vs-penetration-test-vs-purple-team.md) running a known technique with permission.
- **Benign.** Normal activity that looks similar. For the example above, a finance workbook with a legitimate macro. This is how you find false positives before analysts do.
- **Volume check.** Run the converted query over a week or more of production history. How many hits? If the answer is thousands, the rule is not ready.

Keep the samples next to the rule in the repository and run them in CI. When someone changes the rule or the field mapping later, the test shows what broke.

## Tuning without blinding yourself

Tuning is how you cut noise. It is also how you accidentally hide an attacker. Rules for doing it safely:

- **Tune with narrow, specific exclusions.** Exclude one named tool, host group or account, not a whole directory or every admin.
- **Write down why.** Record the reason and a date in the filter or the commit message.
- **Prefer fixing the cause.** If one server triggers the rule daily, ask whether the behaviour should exist at all.
- **Re-check exclusions on a schedule.** Exceptions outlive the reason for them.
- **Lower severity before deleting.** A rule that is too noisy for alerting can still be useful as a hunting query or as context for other alerts.

## Measuring a detection programme

Useful measures, none of which need invented benchmarks:

- **Coverage.** Which ATT&CK techniques have at least one tested rule, and which of those matter most for your environment? Coverage means "tested and working", not "a rule exists".
- **Precision.** Of the alerts a rule raised, what share were true positives, as judged by analysts?
- **Health.** Is the log source still arriving? Alert when a source goes silent.
- **Time to tune.** How long between a rule being flagged as noisy and being fixed?

Do not chase a coverage percentage as a goal. A hundred untested rules are worth less than ten you trust.

## Common mistakes

- **Detecting a tool name instead of behaviour.** Renaming a binary defeats the rule.
- **Copying community rules straight into production.** They are a strong start, written for generic data. Convert, test and tune them for yours.
- **Ignoring log source health.** A perfect rule on a missing log is no detection at all.
- **Treating severity as fixed.** The `level` in a shared rule is a suggestion. Your context may raise or lower it.
- **No ownership.** Give every rule a named team and a review date.

## How exams test this

- **CompTIA CySA+ and Security+**: log analysis, SIEM use, false positives and tuning.
- **CompTIA SecurityX and ISC2 CISSP**: security operations and monitoring programmes.
- **Microsoft SC-200**: writing and tuning analytics rules in Sentinel, which uses KQL.

## What to look at next

- **[Logging and detection](./logging-and-detection.md)** - the foundation: what to log and how alerts are born
- **[SOC detection and response pipeline](../../resources/architecture-patterns/soc-detection-and-response-pipeline.md)** - where detection-as-code fits in the whole SOC
- **[Centralized security logging and SIEM pipeline](../../resources/architecture-patterns/centralized-security-logging-siem.md)** - getting the data your rules need
- **[MITRE ATT&CK for defenders](./mitre-attack-for-defenders.md)** - the map used to tag rules and plan coverage
- **[Endpoint security: EDR and XDR](./endpoint-security-edr-xdr.md)** - the main source of process events

**[📖 MITRE ATT&CK](https://attack.mitre.org/)** - the technique catalogue that Sigma tags refer to

## Check yourself

Try these from memory first, then open each answer.

1. What problem does Sigma solve that a SIEM's own query language does not?
    <details>
    <summary>Answer</summary>
    It lets you write a detection once in a vendor-neutral format and convert it for different SIEMs or data lakes, so rules can be shared and kept in a repository. See: Sigma in plain English.
    </details>
2. Why check the log source before writing a rule?
    <details>
    <summary>Answer</summary>
    If the log is not collected, parsed, or lacks the needed fields, the rule can never fire. See: The detection lifecycle.
    </details>
3. In a Sigma `detection` block, how are multiple fields in one selection combined, and how is a list of values for one field combined?
    <details>
    <summary>Answer</summary>
    Different fields in one selection are ANDed. A list of values for a single field is ORed. See: Selections, modifiers and conditions.
    </details>
4. What three test sets should a rule have before deployment?
    <details>
    <summary>Answer</summary>
    Positive samples that should match, benign samples that look similar but should not, and a volume check against real history. See: What a good test looks like.
    </details>
5. Why is tuning risky?
    <details>
    <summary>Answer</summary>
    Broad exclusions can hide a real attacker. Use narrow, documented exceptions and review them on a schedule. See: Tuning without blinding yourself.
    </details>
