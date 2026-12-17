---
name: person-investment-dossier
description: "Produces a diligence dossier on one person (founder, executive, operator, or investor) as one Markdown file that renders to a designed PDF: a verdict and key points, a verified career chronology with tenure attribution, the operating record against named peers, governance and capital alignment, the litigation and regulatory record with a negative-proof ledger, return or earnings sensitivity, and an off-list reference plan. Covers executives of public companies and founder-CEOs of private companies. Use for founder, executive, or investor diligence; use leadership-track-record for a compact track record."
metadata:
  title: Person Investment Dossier
---

# Person Investment Dossier

The reader decides whether to back, hire, partner with, or buy from one person. Read the report contract (`company-research-report` skill, `references/tables-and-visuals.md`) before drafting; this file never restates its schema. With a local shell, the deliverable is one Markdown file with `subjectType: "PERSON"`, checked with `aventure research report pdf --input dossier.md --check --json`, rendered with `--person-slug <slug>` when aVenture holds the person, and inspected page by page. Without a shell (ChatGPT or another hosted MCP client), run the aVenture reads through `aventure_read` (using the parenthesized operation IDs in Section 1; for a row that gives only a CLI command, find its operation with `aventure_help`, `aventure` §2) and deliver the complete dossier and exhibits directly under Section 6 of `tables-and-visuals.md`.

Standards that hold in every pass:

1. Every claim rests on a primary record (filing, docket, registry, official release) where one exists. aVenture records, press, and directories point to sources; they are not proof. Never cite Wikipedia, headcount scrapers, or data aggregators when a primary record exists. Strip tracking parameters from URLs.
2. Missing private figures stay `Not disclosed` or `Not verified`. A parameterized hurdle is labeled as an equation input, never as a projection for the company.
3. Rules for stored funding rows, corrections, and read-status labels are in the `company-research-report` skill, `references/data-quality-and-evidence.md`.

## 1. Read plan

Start with aVenture; these reads use no search budget.

| Read | Returns |
|---|---|
| `people search --person-name "<name>" --entity-name "<company>"` (`searchPeople`) or `people lookup-exact get --url "<URL or slug>"` (`getPersonLookup`) | Candidates; confirm identity from company and role before reading further |
| `people get --person-id "<id>"` (`getPerson`), `people graph get` (`getPersonGraph`) | Profile and connections |
| `people entities list` (`listPersonEntityAssociations`) | Every company role with dates; current and former |
| `people investments list` (`listPersonInvestments`), `people investor-activity get` (`getPersonInvestorActivity`) | What the person backed and activity counts; check sizes are usually null, so write "not disclosed in aVenture" |
| `people urls list` (`listPersonUrls`), `people blog-posts list`, `people repositories list`, `news list --owner-person-id "<id>"` | Own pages, writing, code, and dated coverage |
| Per employer: `entities fundraise-rounds list`, `entities fundraise-investor-joins list --round "<label>"`, `entities people list --is-current false`, `entities investors list` | Inherited scale, investors by name for each round (a round row's investor count alone names no one), and the bench around the subject |

Then spend search and page reads in this order, which is also the order to cut from when the budget is short: identity and namesakes; the subject's latest primary filings or announcements; registries and dockets; the company's own pages; press only to date and corroborate. With about 20 searches and 25 page reads, give passes 1 and 2 a quarter, pass 3 a quarter, pass 4 a fifth, pass 5 the rest. A search result's summary is not a page: mark claims that rest on one `Not verified`. For a source in PDF, a registry that cannot be queried, or a headline figure with no primary source, follow `references/adversarial-diligence.md` §3.

## 2. Passes

Classify the subject into one archetype (A Large Established Private = `LARGE_PRIVATE`, B Brand-New Emerging Private = `EMERGING_PRIVATE`, C Established Public = `PUBLIC`, D Tiny or Micro SMB = `SMALL_BUSINESS`, the enums in `company-research-report` `references/archetypes.md`) with `references/archetype-playbooks.md`; a founder-CEO of a private company uses its private-company governance rows. Run `references/adversarial-diligence.md` throughout.

1. **Identity and archetype.** Legal name, age or birth year, education, registry identifiers, current and prior entities, the transaction lens, and every excluded namesake.
2. **Chronology and attribution.** Tenure windows (`YYYY-MM`), verified titles, inherited baseline to exit or current scale, and the subject's own decisions separated from co-founders, lieutenants, and market tailwinds. Verify exits against filings, not recaps.
3. **Operating record and peers.** Audited or reported metrics tied to periods, set against three to five named peers or, for archetype D, boutique peer economics.
4. **Governance and alignment.** Board seats, committees, equity and voting control, related-party ties, insider sales against plan dates, and pledging.
5. **Red team and negative proof.** Regulatory, litigation, corporate-standing, and contradiction checks traced to terminal disposition; every query logged with date and outcome.
6. **Reconciliation and hurdles.** Resolve source conflicts, parameterize the return or earnings hurdle, define the evidence triggers and conditions precedent, and design six to ten off-list reference cohorts, each with a kill signal. Never use current insiders as impartial references.

## 3. Outline

Sections are not numbered. `references/exhibits-and-tables.md` gives each exhibit's columns, contract form, and example. Exhibit ids are in parentheses.

- **Report block and Key points.** The verdict states the decision and its main condition; the four headline figures are numbers about the person's record (tenure, capital raised under them, exit value, settlements paid), and the current role goes in the subtitle.
- **Decision summary** (`scorecard`). Ratings for execution, attribution, governance, interlocks, integrity, and key-person depth.
- **Career chronology** (`chronology`, `milestones`). A table and a `TIMELINE` figure of dated milestones.
- **Operating outcomes and peers** (`operating-record`, `peer-benchmark`). `COLUMN` charts for sourced series and a peer table; a `BAR` ranking when peers share one measure.
- **Governance and alignment** (`governance`). Public-executive rows or the private-company rows in the playbooks.
- **Red flags and negative proof** (`red-flags`, `negative-proof`). Substantive findings kept apart from zero-hit checks.
- **Discrepancies** (`reconciliation`).
- **Hurdles and triggers** (`hurdle`, `triggers`). A `MATRIX` return grid or a `WATERFALL` earnings bridge, and the conditions table.
- **Reference plan** (`references`).
- **Gaps and Sources.**

## 4. Quality bar and finish gate

- Each figure has a citation or a basis tag; each chart title states its finding and each reference table takes a plain name; tables stay within eight columns.
- Write the dossier under `aventure-cookbook` §10 Write the Report and apply `aventure-cookbook` §11 Evidence Rules. Keep database-update offers and process notes out of the dossier; state method once, in the gaps section.
- With a shell, clear every warning from `--check` or state why it stands, render with `aventure research report pdf`, read each page, and return the Markdown file, the PDF, and the gaps.
- Without a shell (ChatGPT / hosted MCP), verify every table, chart, citation, and basis tag against Section 6 of `company-research-report/references/tables-and-visuals.md`, return the complete dossier and gaps directly, and note in the hand-off that local PDF rendering was not run there.
