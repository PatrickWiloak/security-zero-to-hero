# CompTIA Security+ (SY0-801) Strategy

How to read the questions, use the 90 minutes and decide when you are ready.

## What kind of exam this is

Broad, not deep. A typical question gives two or three sentences about a situation and four answers that all sound like security. Knowing definitions gets you to two possible answers. Knowing *why one fits better* gets you the mark.

The verbs in the objectives tell you how deep to study:

| Verb | Objectives | What you must do |
|------|-----------|------------------|
| Describe, summarize | 2.2, 2.3, 2.6, 3.3, 4.7, 5.4 | Match a description to a term |
| Explain, compare and contrast | 1.1, 1.3, 2.1, 2.4, 3.1, 3.4, 4.2, 4.4, 5.1, 5.2, 5.3, 5.5 | Know what it is for and how it differs from its neighbor |
| Given a scenario | 1.2, 2.5, 3.2, 4.1, 4.3, 4.5, 4.6, 4.8, 5.6 | Choose or do the right thing |

Study the last group by *doing*: read logs, order firewall rules, rank findings.

## Reading a question

1. **Read the last sentence first.** It tells you what is being asked, so you know what to look for.
2. **Find the deciding word:** *best*, *first*, *next*, *most likely*, *least*.
3. **Find the constraint:** "without affecting production", "cannot be patched", "at the lowest cost". The constraint is usually what separates the last two answers.
4. **Predict the answer** before you look at the choices.
5. **Cross out** anything that solves a different problem, even if it is good practice.

### Worked example

> A factory controller runs software that the vendor no longer updates. It cannot be replaced until next year. Which is the BEST way to reduce the risk now?
>
> A. Install the latest patch. B. Accept the risk. C. Put the controller on an isolated network segment. D. Send operators on awareness training.

*Deciding words:* best, now. *Constraint:* no updates, no replacement. A is impossible. B reduces nothing. D is fine but does not address the controller. C limits who can reach it, which makes it a compensating control. Notice that the question never uses the word "compensating".

### First, next, best

| Word | Think |
|------|-------|
| **First** | What must happen before the others? Often: verify, or contain if harm is happening now |
| **Next** | Which phase are you in, and what follows it? |
| **Best** | Which answer deals with the cause and meets the constraint? |
| **Most likely** | Which explains *all* the evidence, not just some? |

"Contain first" is not always right. One uncertain alert should be verified. Files being encrypted in front of you should be contained.

## Pairs the exam likes to put side by side

If you can separate these, you will save many marks.

| Pair | The difference |
|------|----------------|
| Authentication / authorization | Who you are / what you may do |
| Hashing / encryption | One way / reversible with a key |
| IDS / IPS | Alerts / blocks |
| CVE / CVSS | Name / score |
| Spraying / brute force | Many accounts / one account |
| Poisoning / evasion | Training time / use time |
| Prompt injection / jailbreaking | Follow my instructions / ignore your safety rules |
| RTO / RPO | Time down / data lost |
| Owner / custodian | Decides / implements |
| Controller / processor | Decides why / acts on instructions |
| Role-based / rule-based | By job / same for everyone |
| Policy / standard | Intent / measurable requirement |
| SIEM / SOAR | Notices / acts |
| NetFlow / packet capture | Who and how much / content |
| Backout / fail forward | Go back / fix onward |
| Mitigate / avoid | Continue more safely / stop |
| SLA / SLO | Contract / target |
| MSA / SOW | General terms / one project |
| Targeted / corrective training | A group at risk / after a mistake |

## Using the 90 minutes

Up to 90 questions in 90 minutes is one minute each, and performance-based questions take longer. So multiple choice must go faster than a minute.

| Time | Do |
|------|----|
| 0 to 2 min | Look at the performance-based questions. Do any that are obvious; mark the rest |
| 2 to 60 min | Multiple choice, about 40 seconds each. If you are stuck after a minute, pick your best guess, mark it and go |
| 60 to 82 min | The performance-based questions you left |
| 82 to 90 min | Marked questions |

Adjust it to what you see. Candidates often report a few performance-based questions near the start, but CompTIA does not publish the number or the position.

**Answer everything.** CompTIA does not describe any penalty for a wrong answer, so a guess is better than a blank.

**Change an answer only for a reason**, such as a word you missed. Not because you feel nervous.

### Performance-based questions

These ask you to do something: put firewall rules in order, match attacks to evidence, place devices on a diagram, read a log.

- Read the whole task before you touch anything.
- Do the parts you are sure of first.
- Check that nothing is left empty. CompTIA says partial credit may be given on some of these questions, without saying which, and an empty box cannot earn any.
- You can move on and come back. CompTIA lists Security+ among the exams that use *simulation* questions, and your work on those is saved when you leave.
- The reset button wipes your work on that question only. Use it only if you mean it.

Practice with the tasks in [Scenarios](scenarios.md#performance-based-style-tasks).

**[📖 CompTIA on performance-based questions](https://www.comptia.org/en-us/resources/test-policies/exam-development/performance-based-questions-explained/)** - how each kind works, with one to try

## Traps

- **The strongest-sounding answer.** Full isolation or maximum encryption is often too much for the problem described.
- **True but beside the point.** Training is good; it does not fix an unpatched server.
- **Skipping the process.** "Patch production immediately" without testing or approval is usually wrong, except as an emergency change.
- **Destroying evidence.** Be careful with "reboot" or "reimage" early in an incident.
- **Acting alone.** Paying a ransom, confronting an employee or talking to the press is for management, HR, legal or communications.
- **Blaming the cloud provider** for your own settings.

## Are you ready?

These are our thresholds, not CompTIA's:

- At least 80% on full-length SY0-801 practice exams you have **not seen before**, twice.
- No domain below 70%.
- You can explain why each wrong answer is wrong. If you cannot, you recognized the question and did not learn the idea.

A practice percentage does not convert to CompTIA's 100 to 900 scale.

## The last week and the day

**Last week:** one full practice exam early in the week, then work only on weak areas. Read the [fact sheet](fact-sheet.md) daily. The day before, do a light review and stop early.

**On the day:** bring the identification your confirmation email asks for. At home, run the system test the day before, clear the desk, and sign in early. At a test center, arrive early.

**If you do not pass:** the score report lists the objectives you missed. Study those, not everything. CompTIA requires no wait before a second attempt, and 14 days before a third or later one. You pay again each time unless you bought retake assurance.

**[📖 CompTIA test policies](https://www.comptia.org/en-us/resources/test-policies/)** - identification and the candidate agreement
**[📖 CompTIA retake policy](https://www.comptia.org/en-us/resources/test-policies/comptia-certification-retake-policy/)** - waiting times
