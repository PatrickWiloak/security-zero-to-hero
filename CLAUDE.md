# Security Zero to Hero - Project Instructions

## Overview
**Security Zero to Hero** (<https://security.noblerworks.com/>, GitHub `PatrickWiloak/security-zero-to-hero`) is a free security learning resource: a plain-English path from zero to security engineer (`learn/security-from-scratch.md`), concept pages, compliance guides, a zero trust build, and study guides for security certifications from CompTIA, ISC2, ISACA, Offensive Security, Cloud Security Alliance, AWS, Azure, GCP, IBM, Kubernetes/CNCF, HashiCorp, GitHub and Palo Alto Networks. Cert and provider counts live in `docs/certs.json` (`totals`), not here - don't type them into this file. Certifications are one pillar; the site also serves learners with no exam date.

History: split on 2026-10-21 from `cloud-data-ai-security-zero-to-hero` ("Cloud, Data, AI & Security") into four sibling sites. Cloud, data and AI content belongs in `cloud-zero-to-hero`, `data-zero-to-hero` and `ai-zero-to-hero`; link to them with absolute URLs (cloud., data., ai.noblerworks.com) rather than adding that content here.

## Structure
```
security-zero-to-hero/
├── exams/              # Cert-specific study guides (the certify pillar)
├── learn/              # Plain-English learning content (the learn pillar)
│   ├── concepts/       # Bite-size security topic pages (5-15 min)
│   ├── security-from-scratch.md  # the path from zero to security engineer
│   ├── glossary.md
│   └── youtube.md
├── resources/          # Compliance guides, comparisons, roadmap, projects, practice questions
├── topics/             # Cross-pillar topic indexes (security, IAM)
├── assets/diagrams/    # PNG diagrams (draw.io exports), organized by topic
├── docs/               # Repo-level docs (ARCHITECTURE.md, certs.json, freshness.md, tag-taxonomy.md)
├── .github/site/       # Site chrome: extra.css (staged to assets/site/), home.md (landing page), indexnow-key.txt
├── mkdocs.yml          # Site config; nav is generated, not written here
├── README.md           # Top-level overview
├── STUDY-HUB.md        # Navigation hub
└── CONTRIBUTING.md     # How to contribute
```

## Purpose / Usage
- Study notes and exam prep for security certifications (cert pillar)
- Plain-English security learning for non-cert students (learn pillar)
- Reference: compliance frameworks, security and identity service comparisons, roadmap, interview prep
- Markdown-based knowledge base; `STUDY-HUB.md` is the navigation hub.
- **Also published as a website**: <https://security.noblerworks.com/>, built by `.github/workflows/docs-site.yml` on push to `main`. The site is generated from the markdown as-is - **never restructure content or add frontmatter to satisfy the site build.** Site-only fixes go in `.github/scripts/build-site.py`, which transforms a staged copy in `.site-src/` and never touches the repo's markdown. Theme colour lives in `.github/site/extra.css` (near-black plus the amber accent `#d97706`, Security's colour in the Zero to Hero family; layout ported from gitGood.dev; `mkdocs.yml` sets `primary: custom` so Material's palettes are bypassed). Light-mode text uses `--nw-accent-text` `#b45309` (5.0:1 on white).
- **Site URL is read from `mkdocs.yml` `site_url`** by `notify-indexnow.py`, `check-repo-metadata.py` and the robots.txt step in `build-site.py`. Change it there only. The IndexNow key in `.github/site/indexnow-key.txt` is this site's own; never copy a sibling's.
- **Zero to Hero family bar**: the `announce` block in `.github/site-overrides/main.html` and the CSS block at the end of `.github/site/extra.css` are identical across all four sibling repos. Edit all four together, never one. The "which site?" page (`learn/which-site.md`; ai: `learn/start-here/which-site.md`) is also byte-identical in all four - edit all four together; so is the cross-site learning paths page beside it (`learning-paths.md`, absolute URLs only; re-verify its links against each repo's `git ls-files` when pages move).
- **The site's home page is `.github/site/home.md`, not `README.md`.** A repo front page (banner, badges, repo structure, "star this repo") and a website landing page want different things, so the build renders `home.md` over the staged `README.md`. Editing the README does not change the site's front door - except for the "What's new" bullets, which are extracted from it. Every number on that page is a `{{token}}` filled from `certs.json` and `check-readme-counts.py`; never type a figure into it. See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md#the-home-page-is-not-the-readme).
- Organized by purpose (learn / certify / reference) and within each, by provider.
- Each cert dir has: `README.md`, `fact-sheet.md`, `notes/`, `practice-plan.md`, `scenarios.md`, `strategy.md`.

## House style / conventions

### House style
- No em dashes (-). Use regular dashes (-) only.
- Plain English, short sentences. Avoid emoji in body text (section markers OK).
- Cite vendor docs, don't paraphrase. Use the `**[📖 Title](URL)** - description` link format.
- No verbatim vendor exam questions.

### Visual content standards
- **Mermaid fenced code blocks are the default.** Write the diagram inline in the page that uses it. GitHub renders Mermaid natively, it stays editable in the markdown, and it diffs as text in review.
- Prefer `flowchart TB` / `flowchart LR` over the older `graph` syntax. Use `subgraph` for grouped components. Don't hard-code colours; the diagram has to read in both light and dark themes.
- Mermaid has no alt text, so give each diagram a caption or a sentence of prose saying what it shows.
- **PNG is the exception**, for diagrams too dense to read inline. Save to `assets/diagrams/<topic>/<slug>.png` (topic subdirs created lazily) and embed with descriptive alt text: `![3-tier architecture with load balancer, app servers, and database](../../assets/diagrams/architecture/web-app-3-tier.png)`
- See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md#visual-content-standards) for the full convention.

### Frontmatter convention (new and refreshed pages)
```yaml
---
last-updated: YYYY-MM-DD
applies-to: AWS console as of 2026-Q2          # optional
difficulty: beginner | intermediate | advanced  # optional
reading-time: 10 min                            # optional
---
```
Backfill is opportunistic. Don't add frontmatter to thousands of files in one PR.

### Automation
- `.github/workflows/` - link-check (lychee, weekly + on PR), markdown-lint (markdownlint-cli2), structure-validate (custom scripts), docs-site (MkDocs build + Pages deploy; the build runs `--strict` as a blocking PR gate).
- `.github/scripts/validate-cert-structure.sh` - confirm every cert dir has a README; warn on missing fact-sheet, practice-plan, scenarios, strategy.
- `.github/scripts/build-freshness-ledger.sh` - regenerate `docs/freshness.md` from `last-updated` frontmatter. Run after meaningful content updates.
- `.github/scripts/build-site.py` - stage and build the site. `--serve` for live preview, `--strict` to fail on any broken link or anchor.
- See [docs/freshness.md](./docs/freshness.md) for the per-cert verification ledger.
- **Exam facts are watched** (2026-11-24): the nobler-os loop `exam-watch-z2h-security` checks each exam against the vendor's page about weekly (retiring ones daily) and puts a retired exam or a moved retirement date on local branch `loop/exam-watch-z2h-security`; Patrick lands it (approvals queue), then the exam-change alerts go out. It also runs the freshness report daily, so `freshness.yml` is dispatch-only.

### Counts are checked, not remembered
Every number advertised in `README.md` and `STUDY-HUB.md` is verified by CI. Cert and provider counts come from `docs/certs.json` via `build-certs-index.py --check`. The per-provider tables in both files are **generated** from that index by `build-provider-indexes.py`, between `<!-- BEGIN GENERATED: ... -->` markers - don't hand-edit inside a marked block. Everything else (concept pages, topic indexes, compliance guides, comparisons, word count, doc-link floor, the Repository Statistics block) is verified by `check-readme-counts.py --check`.

**When you add or remove content, run `python3 .github/scripts/check-readme-counts.py --fix` in the same change.** Hand-kept counts drift, and a dated snapshot restated elsewhere reads as a current fact. If you add a new counted claim to the README, add a matching entry to `CLAIMS` in that script - an unchecked number goes stale.

The script counts via `git ls-files`, never a filesystem walk: a local site build leaves a full staged copy of the tree in `.site-src/`, and walking the working directory counts every page twice.

- **Exam-alerts box**: `.github/site-overrides/partials/z2h-alerts.html` is byte-identical in all four Zero to Hero repos (edit all four together); it renders only when `mkdocs.yml` `extra.z2h_alerts_api` is set, on cert main pages (`z2h_cert`, set by the site hook) and the home page. Backend and emails: noblerworks `lambda/z2h-*.ts`. The consent line must keep disclosing the gitGood + Nobler Works mentions.
- **Analytics + cookie banner**: `.github/site-overrides/assets/javascripts/site-analytics.js` is a byte-identical copy of `engineering-standards/scripts/templates/site-analytics.js` (edit there, copy to all eight content sites). Nothing loads from Google before Accept.
- **Search pruning + gitGood box (2026-12-02)**: `.github/scripts/site_hooks.py` noindexes the per-exam template pages (`THIN_CERT_PAGES`) and repo housekeeping pages unless listed in `.github/site/search-earned.txt`; `.github/site-overrides/sitemap.xml` leaves noindexed pages out; exam landing pages get a gitGood practice link from `.github/site/gitgood-practice.json`. Same rule in all four repos - edit together.
- **Pages canonical to cloud. (2027-01-01)**: `.github/site/canonical-cloud.txt` lists pages with the same text as the cloud site; `site_hooks.py` points their canonical + og:url there and drops them from the sitemap (data and security only, hook identical in both). Giving one its own content? Delete its line in the same change. A listed page that no longer exists fails the build.
- **`/llms.txt` (2026-12-09)**: written at build time by the MkDocs hook `.github/scripts/llms_txt.py` (byte-identical in all four repos; ai: `scripts/`) from `mkdocs.yml`, the home page's intro/stat-strip and the nav with each page's description; never hand-keep one. Engineering-standards search-indexing rule 8.

## Docs stay current
- Update README, `docs/`, this CLAUDE.md and TODO.md **in the same commit** as the change that makes them wrong, never in a later cleanup. A stale doc is a bug.
