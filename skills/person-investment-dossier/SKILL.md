---
name: person-investment-dossier
description: "Use for a full report on a founder, executive, operator, or investor when deciding whether to back, hire, or work with them. Covers their roles and results, comparable leaders or companies, ownership and control, documented legal and regulatory matters, and questions for independent references. Use leadership-track-record for a compact track record."
metadata:
  title: Person Investment Dossier
---

# Person Investment Dossier

The reader decides whether to back, hire, partner with, or buy from one person. Read the report contract (`company-research-report` skill, `references/tables-and-visuals.md`) before drafting; this file never restates its schema. With a local shell, the deliverable is one Markdown file with `subjectType: "PERSON"`, checked with `aventure research report pdf --input dossier.md --check --json`, rendered with `--person-slug <slug>` when aVenture holds the person, and inspected page by page. Without a shell (ChatGPT or another hosted MCP client), run the aVenture reads through `aventure_read` (using the parenthesized operation IDs in Section 1; for a row that gives only a CLI command, find its operation with `aventure_help`, `aventure` §2) and deliver the complete dossier and exhibits directly under Section 6 of `tables-and-visuals.md`.

Standards that hold in every pass:

1. Every claim rests on a primary record (filing, docket, registry, official release) where one exists. aVenture records, press, and directories point to sources; they are not proof. Never cite Wikipedia, headcount scrapers, or data aggregators when a primary record exists. Strip tracking parameters from URLs.
2. For missing figures, follow `aventure-cookbook` §10 step 11. Label the inputs to an illustrative calculation as assumptions, not forecasts for the company.
3. Rules for stored funding rows, corrections, and sources that could not be verified are in the `company-research-report` skill, `references/data-quality-and-evidence.md`.

## 1. Read plan

Start with aVenture; these reads use no search budget.

| Read | Returns |
|---|---|
| `people search --person-name "<name>" --entity-name "<company>"` (`searchPeople`) or `people lookup-exact get --url "<URL or slug>"` (`getPersonLookup`) | Candidates; confirm identity from company and role before reading further |
| `people get --person-id "<id>"` (`getPerson`), `people graph get` (`getPersonGraph`) | Profile and connections |
| `people entities list` (`listPersonEntityAssociations`) | Every company role with dates; current and former |
| `people investments list` (`listPersonInvestments`), `people investor-activity get` (`getPersonInvestorActivity`) | What the person backed; a missing amount does not say how much they invested |
| `people urls list` (`listPersonUrls`), `people blog-posts list`, `people repositories list`, `news list --owner-person-id "<id>"` | Own pages, writing, code, and dated coverage |
| Per employer: `entities fundraise-rounds list`, `entities fundraise-investor-joins list --round "<label>"`, `entities people list --is-current false`, `entities investors list` | Company size when the person joined, named investors in each round, and other executives who served with the person |

Prioritize identity; the latest primary filings or announcements; registries and dockets; the company's own pages; then reporting that can date or corroborate a fact. With about 20 searches and 25 page reads, give passes 1 and 2 a quarter, pass 3 a quarter, pass 4 a fifth, pass 5 the rest. For an unreadable PDF, an inaccessible registry, or a figure missing a primary source, follow `references/adversarial-diligence.md` §4.

## 2. Passes

Use `references/archetype-playbooks.md` to select the checks for the subject's main company. If setting the `archetype` field in the report block, use the enum from `company-research-report` `references/archetypes.md`; keep the classification out of the visible report. Use the private-company governance rows for a private founder-CEO. Apply `references/adversarial-diligence.md` throughout.

1. **Confirm identity.** Check legal name, education, relevant registry identifiers, and current and former employers; use other verified facts such as birth year where needed to distinguish people. Keep rejected matches in working notes.
2. **Check roles and results.** Confirm dates (`YYYY-MM`) and titles. Establish what the person inherited and what changed before they left or by the report date. Credit their own decisions only where evidence distinguishes them from the team and market conditions. Verify exits against filings.
3. **Compare business results.** Compare audited or reported figures for like periods with three to five named peers. For a small business, use comparable specialist firms.
4. **Check ownership and control.** Verify board and committee seats, equity and voting rights, related-party ties, insider sales against plan dates, and share pledges.
5. **Check legal and regulatory history.** Verify corporate standing and follow each relevant proceeding to its latest documented status. Resolve contradictory records. Keep query dates and outcomes in working notes under `aventure-cookbook` §11.
6. **Test the decision.** Resolve conflicting sources, calculate which assumptions change returns or earnings, and specify what the reader needs before proceeding. Plan questions for six to ten distinct groups, including people outside the subject's reference list. Current insiders are not independent references.

## 3. Outline

Sections are not numbered. `references/exhibits-and-tables.md` gives each exhibit's columns, contract form, and example. Exhibit ids are in parentheses.

- **Report block and Key points.** The verdict states the decision and its main condition. Use up to four sourced figures about the person's record, such as time in the role, capital raised while they led the company, sale value, or settlements paid. Put the current role in the subtitle.
- **What matters to the decision** (`scorecard`). The findings that bear on the decision and what remains to be checked.
- **Roles and milestones** (`chronology`, `milestones`). A table and a `TIMELINE` of dated events.
- **Business results and peers** (`operating-record`, `peer-benchmark`). `COLUMN` charts for sourced series and a peer table; a `BAR` ranking when peers share one measure.
- **Ownership, board seats, and conflicts** (`governance`). Use the rows that fit a public or private company.
- **Legal and regulatory matters** (`red-flags`). Documented proceedings and findings, with their latest status. Omit this section if there are no supported findings to report.
- **Where sources disagree** (`reconciliation`). Include disagreements that affect the decision.
- **What would change the decision** (`hurdle`, `triggers`). Show returns at different prices or how earnings would change, and identify what the reader needs before proceeding. Use `MATRIX` or `WATERFALL` as appropriate.
- **Questions for references** (`references`).
- **Gaps and Sources.** Apply `aventure-cookbook` §10 to any remaining decision-relevant unknowns.

## 4. Quality bar and finish gate

- Each figure has a citation or a basis tag; each chart title states its finding and each reference table takes a plain name; tables stay within eight columns.
- Write under `aventure-cookbook` §10 Write the Report and apply §11 Evidence Rules. Keep database-update offers out of the dossier.
- With a shell, clear every warning from `--check` or state why it stands, render with `aventure research report pdf`, read each page, and return the Markdown file, the PDF, and the gaps.
- Without a shell (ChatGPT / hosted MCP), verify every table, chart, citation, and basis tag against Section 6 of `company-research-report/references/tables-and-visuals.md`, return the complete dossier and gaps directly, and note in the hand-off that local PDF rendering was not run there.
