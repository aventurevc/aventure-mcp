---
name: sector-research-report
description: "Produces a sector, market, or theme research report as one Markdown file that renders to a designed PDF: a verdict and key points, a stated company set built from aVenture with its inclusion rule, capital flows by year and stage, who leads and who funds them, demand and sizing with measured spend kept apart from forecasts, economics and bottlenecks, risks with observable triggers, and a gaps register. Use for a sector map, market landscape, or thematic report; for one company use company-research-report, for one founder or executive use person-investment-dossier."
metadata:
  title: Sector Research Report
---

# Sector Research Report

The reader decides whether to invest in, build in, or compete in a sector. The deliverable is one Markdown file written to the report contract (`company-research-report` skill, `references/tables-and-visuals.md`) with `subjectType: "SECTOR"` and the sector's name as `title`, checked with `aventure research report pdf --input report.md --check`, rendered with `--out report.pdf`, and looked at page by page. Read the contract before drafting; this file never restates its schema. Read `aventure` and `aventure-cookbook` first for sign-in and visibility filters.

## 1. Build the company set

1. **Boundary and inclusion rule.** Write one sentence naming the buyer, the job, the product category, and the geography, then an inclusion rule (what a company must sell or have shipped) and an exclusion rule. Both go in the report.
2. **Discovery.** Run two or three phrasings of `entities search --semantic-query "<what the product does>" --size 50 --to-file <path>` (`searchEntities`). Semantic hits are noisy: screen each against the inclusion rule from its description. `--text-search` matches company names only, never topics. Filters narrow a pass: `--industry`, `--stage`, `--fundraise-date-announced-range-min <ISO date-time such as 2026-01-01T00:00:00Z>`, and `--count-only true` for a count without records.
3. **Name probes.** List the leaders that outside sources name (publisher rankings, listings, press) and probe each with `entities search --entity-name "<name>"`, including alternate and native-language names. A name not found is a coverage fact, not proof the company is outside the sector; add it to the roster from its own site, labeled "outside aVenture", and keep it out of every aVenture-computed exhibit.
4. **Adjacent companies.** Companies that serve the same buyer without meeting the rule go in a separate table and never into a total.
5. **Coverage statement.** In one short paragraph for the gaps section, say how many companies were considered, how many met the rule, which named companies are not in aVenture's records, and what share of an outside tally the set's capital covers. This is the only place the report describes how the set was built.

A search returns each company's rounds (`fundraiseRound`) and dated figures (`research.detail`, including headcount) inside the record, so one 50-row search replaces 50 round reads; expect about 1.6 MB. Investor names per round need `entities fundraise-investor-joins list --entity-id "<id>" --round "<label>"`, one call per company. A read may warn that records are hidden from the public surface; use such a record as evidence and cite the company's own site.

## 2. What aVenture supports

Per company, aVenture holds rounds, one stored valuation, headcount points, and investors per round. It has no sector aggregate: no operation lists rounds across companies by date, sums dollars by year, or ranks investors. The author computes per-year funding, stage mix, and investor participation from the per-company reads with a script or spreadsheet over the saved files, and each exhibit's note says "computed from N aVenture company records read on <date>; set coverage <share>". The recipes are in `references/exhibit-recipes.md`.

## 3. Data quality

Apply the funding-row rules in `company-research-report`, `references/data-quality-and-evidence.md`, to every company before summing. At sector level also:

- **Mislabeled rounds.** Mergers with a listed shell, acquisitions, and listing events are not venture rounds. Keep an exclusion table (company, stored row, reason) and cite its count in each capital exhibit's note.
- **Currency.** Use one currency per exhibit, name the rate source and date, and list native-currency rows in the note.
- **Stale valuations.** Show the date beside every valuation. With one stored value per company, valuation direction is "not estimable"; say so rather than infer it from round size.
- **Investor names.** Merge a corporate parent and its venture arm only with a source, and show the merge list.
- **Missing fields.** A shell record with no headquarters or founding year keeps its row with `n/d`.
- **Concentration.** When one round moves a year's bar visibly, add the year's total without it to the note.

## 4. Sizing

State three layers separately, each with publisher or source, period, scope, and unit:

- **Measured current spend:** revenue or shipments for a stated period from a statistics agency, a filing, or a named tracker. Spend the first three searches on the primary "state of the sector" source before company news.
- **Supply-side floor:** the sum of company-stated or filed revenue for the set, with the share of companies that disclose revenue.
- **Publisher forecasts:** each with publisher, date, base year, and scope. Show ranges. When scopes differ (units versus revenue, one country versus global), choose no base.

Build a bottom-up estimate with `market-sizing` only when buyer counts and prices exist; otherwise write "not estimable" and name the missing inputs. A primary page that cannot be opened is labeled "search summary" in Sources, and its figure stays out of the verdict.

## 5. Outline

Sections are not numbered; exhibit forms are the contract's. Recipes for each exhibit are in `references/exhibit-recipes.md`.

- **Report block and Key points.** The verdict states the sector's size, capital, concentration, and binding constraint with the main condition. Metrics: companies in set, capital in the window, measured spend with period, and the top-five share of capital.
- **Sector definition and inclusion rule.** The boundary sentence, a table of in, out, and adjacent with reasons, and the coverage statement.
- **Capital flows.** `COLUMN` of equity raised by year; a second `COLUMN` of rounds per year; `SEGMENT` of the window's capital by stage; a table of the largest rounds.
- **Who leads.** `BAR` of companies ranked by total raised with the largest named in `emphasis`; a comparable table (Company, Headquarters, Founded, Total raised, Latest round, Valuation with date, Headcount with date, Source).
- **Investor map.** A table of the most active investors by companies backed and rounds led in the window, and a table of investor types.
- **Demand and sizing.** The three sizing layers as tables; a `COLUMN` or `LINE` of measured spend by period when a series exists; scenario ranges as `RANGE`.
- **Economics and bottlenecks.** Cost drivers, unit prices, supply constraints, each with mechanism, evidence, and date; a Five Forces table when `porters-five-forces` runs.
- **Exits and valuation environment.** Listings, acquisitions, and mergers with announcement and completion dates, as a `TIMELINE` figure.
- **Risks and what would change the view.** Ranked risks, each with an observable signal, threshold, and date; the two or three measurable signals that would reverse the verdict.
- **Gaps.** Per claim: not disclosed, not found, conflicting, or search summary only; the set's coverage limits; the exclusion table.
- **Sources.** One line per source with read status.

## 6. Quality bar and finish gate

- Every exhibit's title states its finding, its subtitle names measure, unit, and period, and its note says how it was computed and what it excludes.
- Write for the reader, not about the research: say what is on record and what is not disclosed, and never narrate rows, hits, probes, searches, or "this run" in the body. State method once, in the gaps section.
- Numbers carry currency, unit, period, and as-of date. Funding is not revenue; an announced forecast is not a measurement; unknown is not zero.
- Clear every `--check` error and warning or state why a warning stands. Render, then read each page. Return the Markdown file, the PDF, and the gaps.
