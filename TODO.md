# TODO

Working task list for **security-zero-to-hero** (Security Zero to Hero, <https://security.noblerworks.com/>). Read this at the start of a work session and keep it current as work completes - check items off with a date, add follow-ups as they surface. Stale TODOs are worse than none. Open actions only; history lives in git and CHANGELOG.md.

---

## llms.txt (2026-12-09)

- [x] ✅ 2026-12-09 live, 200. Was: 2026-12-10 (Claude) after the deploy, check `curl -sI https://security.noblerworks.com/llms.txt` is 200 and the key-facts numbers match the home page; then tick engineering-standards TODO (llms.txt, rule 8).

## Search pruning (2026-12-02)

- [ ] 2027-01-13 Judge: Search Console `sc-domain:noblerworks.com`, pages on security.noblerworks.com with impressions in the last 14 days vs 4 (2026-11-17..30). Still mostly "Crawled - currently not indexed" (URL Inspection)? Prune deeper: zero-impression `resources/` leaves next.
- [x] 2026-12-02 Template pages + housekeeping noindexed and out of the sitemap (581 -> 452 URLs); 16 exam landing pages link to their gitGood practice page. Old github.io addresses checked: all 301 here, no duplicates.

## Exam-change alerts (2026-11-24) - noblerworks CHANGELOG 2026-11-24
- [x] 2026-11-24 Exam-alerts box ON in all four sites (backend live, OPTIONS 204, test signup 200). Check 2026-11-25 that the first daily run logged `z2h.alerts_run` with a baseline.

## ✍️ Content refill (loop content-refill; nobler-os docs/LOOPS.md)
- [ ] 2027-02-06 Pat: review 1 loop-drafted guide page(s) ("Insider threat programs"), then `publish per drafts/README.md: drafts/learn/concepts/insider-threat-programs.md` ✏️ 2026-12-31 (todo-sweep): still open - draft still in drafts/learn/concepts/, no learn/concepts copy, only commit is b15de18 (the draft); needs Patrick's review
- [ ] 2027-02-06 Pat: review 1 loop-drafted guide page(s) ("Detection engineering and Sigma rules"), then `publish per drafts/README.md: drafts/learn/concepts/detection-engineering-and-sigma-rules.md` ✏️ 2026-12-31 (todo-sweep): still open - draft still only under drafts/ (commit 04a6d7c), no published copy in learn/concepts, no later commit; needs Pat's review
- [x] 2026-12-13 Pat: review 1 loop-drafted guide page(s) ("DNSSEC explained"), then `publish per drafts/README.md: drafts/learn/concepts/dnssec-explained.md` ✅ 2026-12-19 published after an RFC/IANA check (6d3d706; RFC 9904/9905, SP 800-81r3)
- [x] 2026-12-06 Pat: review 1 loop-drafted guide page(s) ("Active Directory and Kerberos basics for defenders"), then `publish per drafts/README.md: drafts/learn/concepts/active-directory-and-kerberos-basics.md` ✏️ 2026-12-09 (todo-sweep): still open - draft still only in drafts/learn/concepts/ (added in 4da6e4d), no learn/concepts/ copy or publish commit ✅ 2026-12-19 published after a Microsoft Learn / ATT&CK check (6d3d706)
- [x] 2026-11-30 published both loop drafts after a source check (IC3 PSA, Microsoft, DORA RTS 2025/1190, PCI DSS 11.4): `resources/playbooks/business-email-compromise.md`, `learn/concepts/red-team-vs-penetration-test-vs-purple-team.md`.
- [x] 2026-11-29 Pat: from 11-15 the `queue-z2h-security` loop builds content items (gaps, deepening, new certs) from [QUEUE.md](QUEUE.md) on local `loop/queue-q-NNN` branches; read and land each per QUEUE.md "Landing a built item" (expires 14 days). ✏️ 2026-11-25 not yet: no `loop/queue-q-*` branch waiting (QUEUE.md items are approved or done); re-dated to the 11-29 expiry. ✅ 2026-11-30 expired with nothing to land: no loop/queue-q-* branch exists.
- [x] 2026-11-30 first `content-z2h-security` run: both drafts published (line above); `drafts/` is empty again.

## Split from cloud-data-ai-security-zero-to-hero

- [x] 2026-10-21 Split from cloud-data-ai-security-zero-to-hero on 2026-10-21: security-only README, Study Hub, home, learn/topic indexes, new `learn/security-from-scratch.md`, amber accent, new IndexNow key, social card, family cross-links.
- [x] 2026-10-27 live. Patrick: push, then confirm the Pages deploy serves <https://security.noblerworks.com/> (custom domain + DNS are outside this repo).
- [x] 2026-11-24 verified (docs audit): Pages run 45444006927 logged `IndexNow accepted: HTTP 200`. Was: After the first deploy: the "Notify IndexNow" step says `IndexNow accepted` (a first-run 403 `SiteVerificationNotCompleted` is normal; re-run `notify-indexnow.py --all`). Key file: `https://security.noblerworks.com/<key>.txt`.
- [x] 2026-11-09 submitted `https://security.noblerworks.com/sitemap.xml` to Search Console via API.
- [ ] Patrick: Bing Webmaster Tools -> submit `https://security.noblerworks.com/sitemap.xml`.
- [x] 2026-10-21 `check-repo-metadata.py --fix` run and topics set.
- [x] 2026-10-27 social preview uploaded (`assets/brand/social-preview-1280x640.png`; GitHub reports a custom image).
- [x] 2026-10-21 Primary button fill darkened to `#b45309` (5.02:1 white text); cloud done the same day.

## Tooling

- [x] 2026-11-10 Freshness workflow on main; dispatched run 42795039513 green: 94 pages, 8 over 120 days (all `last-updated: 2026-05-03`, 191 d), 15 undated READMEs, none near the 365-day fail.
- [ ] 2026-12-15 Re-verify the 8 fact-sheets (GCP PCSE, GHAS, Boundary, Vault, IBM, KCSA, OSCP, PCNSA) (2026-05-03) on vendor pages, bump `last-updated` (365-d fail: 2027-05-03); date or exempt the 15 undated READMEs. `python3 .github/scripts/check-freshness.py --days 120`. ✏️ 2026-12-30 needs a session: 8 vendor pages to read + bump last-updated + freshness run (~30-45 min); not started in the overdue triage.
- [x] 2026-11-07 Cross-site learning paths (7 routes, `learn/learning-paths.md`, byte-identical in all four repos, linked from which-site, learn hub and home). Pushed and live (checked 2026-11-24).
- [x] ✅ 2026-12-09 cloud's 12-01 check (79 URLs 200, AI-103/DVA-C03 swap) ported; file byte-identical in all four. Was: 2026-12-07 re-verify every link in `learn/learning-paths.md` against each repo's `git ls-files` (script: loop the URLs through the four trees) and the matching certs against current exam codes.
- [ ] 🟡 `.github/scripts/site_hooks.py` has drifted from ai-zero-to-hero's port - one canonical module all sites vendor (with a sync check), or record the fork. S-M, low.
- [ ] 🟡 `glossary-add-anchors.py`, `glossary-autolink.py`, `glossary-upgrade-existing-links.py` are the documented manual glossary pipeline; delete only if it is retired.
- [x] 2026-11-07 `check-code-fences.py` added and heading-anchor validation folded into `check-internal-links.py` (184 anchors, 0 broken; ids match the strict build on all 529 comparable pages); both blocking in `structure-validate.yml`.

## Author bio counts

- [x] 2026-11-10 Pat decided: no cert count in the home-page bio; keep "multi-cloud certified" (same as cloud-zero-to-hero)
- [x] ✅ 2026-11-06: 2026-11-05: Database Specialty lapses - `README.md` (top bio line and About the Author) goes from 19x multi-cloud / 14x AWS / 64 to **18x / 13x / 63** (source `go-to-market/claims.md`).

## Exam changes (from the 2026-10-16 retired-exam sweep)

- [ ] Successors: AZ-500 -> SC-500 (third-party only; confirm on learn.microsoft.com before writing); AWS SCS-C03 guide written 2026-11-07 (SCS-C02 kept as reference, marked superseded). Decide whether the retired SCS-C02 and AZ-500 guides stay as reference or are pruned.
- [ ] 2026-11-14 CISM: when ISACA's outline page shows the 2026 task and knowledge statements, reconcile notes 01-05 and drop the 2022 weights and `exam-retires` (exams/isaca/cism). ✏️ 2026-11-07 re-dated 2026-11-14: ISACA outline page fetched 11-07 but no 2026 task/knowledge statements confirmed read-only; recheck ✏️ 2026-12-30 ISACA page now shows 2026 weights 18/20/33/29 + "Supporting Tasks" (no knowledge statements, no date); repo weights already 2026. Needs a session: reconcile notes 01-05 vs the task list, drop 2022 weights.
- [x] 2027-01-31 Security+: rebuild the guide on SY0-801 in place (notes 06 covers it until then), keep a SY0-701 note until 2027-06-11. ✏️ 2026-11-22 launch confirmed: CompTIA V8 page says launched 2026-11-17, max 90 Qs, 90 min, 750; README/fact-sheet banners updated. [L] ✅ 2027-01-01 rebuilt from CompTIA's SY0-801 objectives v2.0: 27 of 27 objectives, 46 questions, 291 flashcards, weights 16/24/19/27/14, price $439; notes 06 is now the SY0-701 page (same address). Next: the two lines below.
- [ ] 2027-01-31 gitGood Security+ is still SY0-701 (100 questions + guide copy, no sync script). In gitgood.dev: copy `exams/comptia/security-plus/` from here over `content/certifications/exams/comptia/security-plus/` and fix relative links; rebuild `src/data/cert-practice/comptia-security-plus.ts` and `src/data/flashcards/comptia-security-plus.ts` on 16/24/19/27/14; update `src/data/cert-exam-versions.ts`; drop `comptia/security-plus` from `src/lib/cert-retirement.ts` (gitgood.dev TODO tracks the bank). Then put `comptia/security-plus` back in `.github/site/gitgood-practice.json` here.
- [ ] 2027-06-12 Security+: SY0-701 English retired 2027-06-11; cut the SY0-701 banner in README/fact sheet to one line, keep notes 06 until the translations end 2027-08-13.
- [x] 2026-12-23 CySA+: CS0-003 retired in English; trim the CS0-003 notices in README and fact sheet. ✅ 2026-12-20 trimmed to one line each (date-neutral wording, safe before and after 12-22)
- [ ] 2027-03-24 CySA+: CS0-003 translations end 2027-03-23; drop the remaining CS0-003 line from README and fact sheet.
- [ ] 2027-04-15 CISSP: 2027 outline live; move weights and Domain 1 name into README/fact sheet, fold notes 09 into notes 01-08, drop `exam-retires`.
- [x] 2026-11-06 GitHub Advanced Security guide says 2 years, matching GitHub certs (vendor page read, cloud TODO [H]).
- [ ] PCNSA: Palo Alto's page no longer lists PCNSA and promotes Network Security Analyst; check retired vs renamed [M].
- [ ] Unverified exams: HashiCorp `boundary-associate` is on no HashiCorp exam list [M]; the IBM Cloud Security Engineer code/title pairing is suspect [L]; OSCP content vs the current exam. Patrick or a fresh session: check the vendor pages by hand before editing.
- [ ] New-guide candidate: HashiCorp Vault Operations Advanced (verify the code first) [L].
- [x] 2026-10-22 CC, CCSP, CISA, CKS, SC-401, CCSK pages updated to the current official outlines (CHANGELOG 2026-10-22 (5)).

## Content backlog (ranked)

- [x] 2026-11-07 AI governance + AI security guides (IAPP AIGP, ISACA AAISM and AAIA, CSA TAISE) built as 4 local commits, NOT pushed: ship at wrap-up via the train. All four link ai.noblerworks.com/safety/. ✅ 2026-11-08: pushed.
- [ ] AIGP unverified: exam price, delivery, languages, scored/unscored split (IAPP pages unreadable or silent); ISO 42001 abstract read from national-body mirrors (iso.org blocked); South Korea AI Basic Law and US state laws not fetched. Re-check on iapp.org.
- [ ] AAISM unverified: outline effective date beyond "June 2025" label; guide leans on NIST AI 100-1/100-2/600-1, OWASP LLM Top 10 pages (descriptions for LLM01-04, 09 read as titles only). Re-check against the live ISACA outline at the next 180-day pass.
- [ ] AAIA unverified: outline effective date beyond "June 2025" label (candidate guide is (c) 2026); qualifying-credential list may change. Re-check on isaca.org/credentialing/aaia.
- [ ] TAISE unverified: certificate validity/renewal, languages, module-level weights beyond the equal 6 questions per module (prep kit Knowledge Guide and curriculum are downloads, not read). Notes use CSA module titles plus NIST/OWASP/EU AI Act/AICM primary sources.

1. ~~Defensive labs~~ done 2026-11-07 (container scan with SBOM, least-privilege IAM review, IR tabletop; see Wave 3 below).
2. **Cert gaps**: CompTIA PenTest+, Cisco CyberOps Associate, GIAC GSEC and GCLD. EC-Council CEH is Patrick's to write (blocked by the safety check three times; drafts in `~/.cache/ceh-draft-2026-09-29/`). New providers need entries in `PROVIDER_HIGHLIGHTS` / `PROVIDER_EMOJI` (`build-provider-indexes.py`).
   ISC2 SSCP, AWS SCS-C03, CompTIA SecurityX (CAS-005) and Google Professional Security Operations Engineer written 2026-11-07 (vendor pages and outlines read; SSCP and SecurityX price and CPE/CE terms and the Google exam's base validity are not on the vendor pages, so left as not verified).
   - [x] 2026-11-07 Google SecOps Engineer reworked to exam guide 2.0 (weights 13/20/18/20/18/11 read from the PDF; new task 2.3, GTI as third platform). Decision: the cert page text still links the original guide and does not say which the live exam follows, so notes follow 2.0.
   - [x] 2026-12-16 Google SecOps Engineer: recheck <https://cloud.google.com/learn/certification/security-operations-engineer> for the guide link and which version is live. Unverified in notes 2.0: GTI LiveHunt/DTM docs (no SecOps ingestion page found), Triage and Investigation Agent playbook action, MCP specifics. ✏️ 2026-12-09 (todo-sweep): re-dated 2026-12-16 - page still links the original guide (no 2.0 link, no version or effective date shown; same 6 topics, 2h, $200, 50-60 Qs), so live version still undetermined; PDFs and the GTI/Triage/MCP docs not checked (no PDF reader) ✅ 2026-12-30 page's "View exam guide" link now serves a byte-identical copy of the 2.0 PDF (names MCP, LiveHunt/DTM, Triage Agent), so 2.0 is live; README + fact-sheet updated. GTI LiveHunt/Triage/MCP doc specifics still unverified (low).
   - [x] 2026-12-15 SecurityX: CompTIA lists a draft V6 objectives PDF on its "exam objectives under development" page (no code or date). Recheck for the CAS-005 successor and its launch; fetch the CAS-005 objectives PDF (not linked on the SecurityX page) and add the numbered objectives. ✅ 2026-12-30 V6 draft still listed, no code or date. Added the 23 numbered CAS-005 objectives to fact-sheet.md from CompTIA's V5 objectives PDF (doc v7.0, 2026-07).
3. ~~Topic indexes~~ done 2026-11-07 (detection and response, governance and compliance, application security).

## 2026-10-21 content expansion follow-ups

- [ ] 2026-11-08 Run `resources/hands-on-projects/centralized-logging-and-alerting.md` and `harden-a-linux-server.md` end to end in a sandbox; fix any command that fails. ✏️ 2026-12-30 needs a session: logging project needs a sandbox AWS account (CloudTrail/EventBridge/SNS + an SG), hardening needs a throwaway Ubuntu 24.04 VM (not docker); ~1h each.
- [x] 2026-11-08 Weekly lychee run: if fidoalliance.org or iso.org links (403 to bots) fail, add them to `.lycheeignore`. ✅ 2026-11-08: 0 failures in the 11-07 and 11-02 runs; 403 is accepted, no ignore needed.

## 2026-10-22 content round follow-ups

- [x] 2026-11-10 CMMC Phase 2 did not start: DoW suspended it 13 July 2026 (Phases 3-4 on hold, Reform Task Force). `cmmc.md` "as of" line, phase table and status updated.
- [ ] 2027-01-15 CMMC: check the DoW CIO page (bot-blocked, by hand) for the task force outcome or a Phase 2 restart/rulemaking; update the phase table in `resources/compliance-guides/cmmc.md`. ✏️ 2026-12-19 not yet: dodcio page 403s to fetch; Hunton (Nov 2026) says the 07-13 pause stands, no restart or rulemaking; cmmc.md already says this. Recheck 2027-01-15.
- [x] 2026-12-01 NIS2: by hand (bot-blocked), check transposition status and the 2026-01-20 amendment proposal on the Commission page; update `nis2.md`. ✅ 2026-12-05 pages fetched fine: 19 reasoned opinions (2025-05-07), transposition page updated 2026-11-23; amendment 2026/0012(COD) still a proposal (ITRE draft, plenary fc. 2027-03); `nis2.md` updated
- [ ] 2027-03-15 NIS2: check whether the amendment (2026/0012(COD)) passed its March 2027 first reading; update the table in `resources/compliance-guides/nis2.md`.
- [x] 2026-12-01 DORA: check the ESAs' CTPP list and TLPT RTS for updates; update `dora.md`. ✅ 2026-11-25 no revised CTPP list (2025-11-18 list of 19 stands); added 2026-01-14 EU-UK MoU, 2026 oversight cycle, TLPT RTS = DR (EU) 2025/1190.
- [ ] 2027-01-31 Snowflake case study: add Moucka's sentence (justice.gov) to the timeline in `resources/case-study-snowflake-customer-breaches-2024.md`. 11-06: set for 10-27, no sentence reported; DOJ case page last updated 08-07. ✏️ 2026-11-25 not yet: case page still 08-07, no sentence on justice.gov or in press; re-check 2026-12-15. ✏️ 2026-12-30 still no sentence in press (latest coverage = 08-05 plea; 10-27 hearing passed without reports, likely continued); re-dated.
- [x] 2026-11-06 Snowflake case study updated: phase 3 window passed, but Snowflake does not say it is complete (per-account dates, may be extended).
- [x] 2026-11-08 Weekly lychee: if gao.gov (403 to bots) or community.progress.com (JS-only) links in `resources/case-study-*.md` fail, add them to `.lycheeignore`. ✅ 2026-11-08: 0 failures in the 11-07 and 11-02 runs; no ignore needed.

## Distribution

- [ ] Patrick: submit to awesome lists (awesome-security, awesome-cybersecurity, awesome-certifications) and post one useful page each to r/CompTIA, r/cybersecurity, r/cissp, linking back.

## Content gaps (2026-11-07 review)

Plan: [docs/content-gaps-2026-11-07.md](docs/content-gaps-2026-11-07.md). Waves 3 and 5 are already listed above.

- [x] 2026-11-25 Gap review [docs/content-gaps-2026-11-25.md](docs/content-gaps-2026-11-25.md): 5 waves (SC-500 guide, day-one on-ramp, lab/cert fixes, 4 pages, labs) ✅ 2026-11-25 listed in nobler-os content.json (`14b3b2568`), loop builds the waves; Wave 3 SCS-C03 lab tags done by hand.

- [x] 2026-11-07 Wave 1: incident response playbooks (`resources/playbooks/`: leaked key, phishing triage, OAuth grant, ransomware first hour, lost laptop, public bucket).
- [x] 2026-11-07 Wave 1: roadmaps + interview guides for SOC analyst, GRC, AppSec, cloud security.
- [x] 2026-11-07 Wave 1 pushed (`9a0509b` is on origin/main, checked 2026-11-24). Patrick or a fresh session: hand-check the new pages' vendor links read as described (reachability was tested, wording was not). ✅ 2026-11-25 34/34 links read: 3 fixed (OWASP 2025 wording, dead AWS support page, Entra consent link).
- [x] 2026-11-07 Wave 2: concept pages - OWASP API Top 10, secure SDLC/DevSecOps, security headers + CSP, ATT&CK for defenders, forensics, threat intel, privacy engineering.
- [x] 2026-11-07 Wave 4: six compliance guides (`sox-itgc`, `us-state-privacy-laws`, `cis-controls-v8`, `nist-sp-800-53`, `eu-cyber-resilience-act`, `sec-cyber-disclosure-rule`) and case studies Change Healthcare, MGM, Colonial Pipeline. Local commits, not pushed; the train pushes at wrap-up.
- [x] 2026-11-07 Wave 3: topic indexes (`topics/detection-and-response.md`, `governance-and-compliance.md`, `application-security.md`) and labs (`container-image-scan-with-sbom`, `least-privilege-iam-review`, `cloud-incident-response-tabletop`).
- [ ] 2027-02-28 Pat: Labs: run `cloud-incident-response-tabletop.md` once with a real person or team and fill its Results table (NOT RUN, design only); edit the playbooks with the gaps found. ✏️ 2026-11-30 needs real participants, which Claude cannot supply: re-dated from 11-29; Claude fills Results and playbook gaps from his notes after. ✏️ 2026-12-28 (todo-sweep): still open - Results table in the lab is still empty and the page still says NOT RUN; no commits to it since 2026-11-25. ✏️ 2026-12-30 re-dated in triage (was 2026-12-13): Needs real tabletop participants; low priority study content
- [x] 2026-11-22 SBOM lab step 6 + IAM rewrite lint ✅ 2026-11-22 run: nginx 1.25.0 659 matches/288 fixable vs 1.30.7 481/2 (gate exit 0); rewritten `02` policy clean in Parliament 1.6.4 and review.py. Pasted into both labs.
- [ ] 2027-02-28 Pat: real-account IAM pass for `least-privilege-iam-review.md` (last-accessed data, policy generation, unused-access findings) needs your sandbox AWS account; paste output into the lab's NOT RUN bullets. ✏️ 2026-12-30 re-dated in triage (was 2026-12-20): Needs a sandbox AWS account and analyzer spend decision; low priority lab
- [x] 2026-11-24 pushed (docs audit): the Wave 3 and Wave 5 flashcard commits are on origin/main (e.g. `4fffddb`, `4790244`).
- [x] 2026-11-29 Hand-check Wave 4 still open (second pass 2026-11-07 settled CRA Art 32, AL/OK dates): PCAOB AS 2201 wording (403), LA/VT laws, CCPA threshold (503), 192.7M Change figure (HHS 403), Colonial DOJ page. Log: docs/verification-2026-11-07.md. ✏️ 2026-11-25 done: CCPA ($26,625,000), LA Act 502, VT Act 145, Colonial DOJ. Not yet: PCAOB (Cloudflare 403) and HHS 192.7M (403); Patrick to read both in a browser. ✅ 2026-11-30 PCAOB AS 2201 (.36, .47) and HHS 192.7M (31 Jul 2025) read via Internet Archive copies; pages updated.
- [x] 2026-12-01 SEC cyber rule: checked 2026-11-07, no proposal to amend Item 1.05/106 (trade-group letters only); recheck sec.gov, update `sec-cyber-disclosure-rule.md` Status. ✅ 2026-12-30 sec.gov 2026 proposed rules (26, through 12-11): none names Item 1.05/106 or cyber disclosure; Status section re-dated 2026-12-30 with that note.
- [x] 2027-01-01 CCPA ADMT rules start; re-read cppa.ca.gov and update `us-state-privacy-laws.md` (also state law effective dates, e.g. Connecticut 2026-07-01 amendments, Vermont 2028). ✅ 2026-12-27 no ADMT delay/amendment on cppa.ca.gov; added 2027 CPI figures ($28,488,750), late-2026 enforcement, CT PA 25-113; VT site unreadable, kept Act 145 link
- [x] 2026-12-01 EU CRA: check the Commission page for implementing acts, harmonised standards or amendments before 2027-12-11; update `eu-cyber-resilience-act.md`. ✅ 2026-11-25 added 2025-11-28 IA, 2025-12-11 DA, M/606 amended 2026-11-10 (+3 months); no OJ-cited standards, no CRA amendment.
- [ ] 2027-03-01 EU CRA: re-check the Commission CRA pages for harmonised standards cited in the OJ, the EUCC delegated act and any amendment; update `eu-cyber-resilience-act.md`.
- [x] 2026-11-07 Flashcard decks for `gcp/cloud-security-engineer` and `hashicorp/vault-associate` (Key terms sections in their notes).
- [ ] Flashcard decks still missing: `azure/az-500` skipped on purpose (retired 2026-08-31, reference only); `hashicorp/boundary-associate` skipped (exam unverified, only 6 cards). Revisit if either guide is kept or verified.
- [x] 2026-11-07 "Check yourself" quiz (3-4 questions, collapsed `<details>` answers) at the end of all 34 concept pages; strict build verified.
- [x] 2026-11-07 Check yourself commits pushed (`c1fa552`, `5c2bc95` on origin/main, checked 2026-11-24). Patrick or a fresh session: skim a few answers against their pages (written from the page text only; `owasp-api-security-top-10-explained.md` also has an older "Quick self-check"). ✅ 2026-11-25 12 answers on 3 pages match their sections; 2 questions/answers had lost their quotes, fixed.

## 🔎 Exam watch (loop exam-watch; nobler-os docs/LOOPS.md)

- [x] 2026-12-05 (Claude) CISM - Certified Information Security Manager: vendor lists CISM 2026 outline (guide covers CISM 2022 outline (2026 outline from 2026-11-03)), [source](https://www.isaca.org/about-us/newsroom/press-releases/2026/isaca-updates-cism-exam-content-outline-factoring-in-todays-technologies-security-responsibilities) "the updated CISM exam will be available on 3 November 2026" - new guide or update needed (exam-watch exams/isaca/cism -> CISM 2026 outline) ✏️ 2026-12-08 (todo-sweep): Claude's - doc work only. 7d47d64 (10-22) already added the 2026 weights and notes 05, but fact-sheet.md still says `exam-version: CISM 2022 outline` and `exam-retires: 2026-11-03`; the rest overlaps the 2026-11-14 CISM line above ✅ 2026-12-14 fact-sheet + README + certs.json now say CISM 2026 outline (live 2026-11-03), exam-retires dropped; task/knowledge reconcile stays on the 11-14 line
- [x] 2026-12-21 Certified Kubernetes Security Specialist (CKS): vendor lists Kubernetes v1.37 (guide covers CKS), [source](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) "The exam is based on Kubernetes v1.37" - new guide or update needed (exam-watch exams/kubernetes/cks -> Kubernetes v1.37) ✅ 2026-12-22 README + fact-sheet now say v1.37; weights unchanged; price $395 -> $445 (vendor page)
