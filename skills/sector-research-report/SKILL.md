---
name: sector-research-report
description: "Produces a sector, market, or theme research report as one Markdown file that renders to a designed PDF: a verdict and key points, a stated company set built from aVenture with its inclusion rule, capital flows by year and stage, who leads and who funds them, demand and sizing with measured spend kept apart from forecasts, economics and bottlenecks, risks with observable triggers, and a gaps register. Use for a sector map, market landscape, or thematic report; for one company use company-research-report, for one founder or executive use person-investment-dossier."
metadata:
  title: Sector Research Report
---

# Sector Research Report

The reader decides whether to invest in, build in, or compete in a sector. Read `aventure` and `aventure-cookbook` first for sign-in and visibility filters, and read the report contract (`company-research-report` skill, `references/tables-and-visuals.md`) before drafting; this file never restates its schema. With a local shell, the deliverable is one Markdown file with `subjectType: "SECTOR"` and the sector's name as `title`, checked with `aventure research report pdf --input report.md --check --json` (Section 5 of the contract gives the required CLI version), rendered with `--out report.pdf`, and inspected page by page. Without a shell (ChatGPT or another hosted MCP client), run the aVenture reads through `aventure_read` and deliver the complete report and exhibits directly under Section 6 of `tables-and-visuals.md`.

## 1. Build the company set

1. **Boundary and inclusion rule.** Write one sentence naming the buyer, the job, the product category, and the geography, then an inclusion rule (what a company must sell or have shipped) and an exclusion rule. Both go in the report.
2. **Discovery.** Run two or three phrasings of `entities search --semantic-query "<what the product does>"` (`searchEntities`). With a shell, add `--size 50 --to-file <path>` so the whole page lands in a file. Without a shell, the hosted server cuts a JSON result at a size cap, so page with a small `query.size` and `query.page` (pages count from 0), check every response for `truncated: true` and shrink the page when it appears, and treat the roster as complete only after a page returns fewer rows than its `query.size`. Semantic hits are noisy: screen each against the inclusion rule from its description. `--text-search` matches company names only, never topics. Filters narrow a pass: `--industry`, `--stage`, `--fundraise-date-announced-range-min <ISO date-time such as 2026-01-01T00:00:00Z>`, and `--count-only true` for a count without records.
3. **Name probes.** List the leaders that outside sources name (publisher rankings, listings, press) and probe each with `entities search --entity-name "<name>"`, including alternate and native-language names. A name not found is a coverage fact, not proof the company is outside the sector; add it to the roster from its own site, labeled "outside aVenture", and keep it out of every aVenture-computed exhibit.
4. **Adjacent companies.** Companies that serve the same buyer without meeting the rule go in a separate table and never into a total.
5. **Coverage statement.** In one short paragraph for the gaps section, say how many companies were considered, how many met the rule, which named companies are not in aVenture's records, and what share of an outside tally the set's capital covers. This is the only place the report describes how the set was built.

The search defines the company set and returns each company's dated figures (`research.detail`, including headcount) inside the record; with a shell, expect about 1.6 MB for 50 rows. It also returns each company's rounds (`fundraiseRound`), but only the 20 most recent: a company that shows fewer than 20 is complete as returned, and a company that shows 20 needs `entities fundraise-rounds list --entity-id "<id>" --size 200` (then `--page 1`, `--page 2`, and so on while the response reports more pages) before any sum uses it. Investor counts come from paging `entities fundraise-investor-joins list --entity-id "<id>" --size 200` with no `--round`, which lists the investors of every round of the company; join each row to the rounds kept by its round id and drop rows for rounds outside the report's window. A read may warn that records are hidden from the public surface; use such a record as evidence and cite the company's own site.

## 2. What aVenture supports

Per company, aVenture holds rounds, one stored valuation, headcount points, and investors per round. It has no sector aggregate: no operation lists rounds across companies by date, sums dollars by year, or ranks investors. Compute per-year funding, stage mix, and investor participation from the per-company reads with a script or spreadsheet over saved files, and note on each exhibit "computed from N aVenture company records read on <date>; set coverage <share>". Through hosted MCP without a shell, a large read is cut at a size cap and a total over a cut read looks complete but is not. Read each company's rounds and investors with `format: "json"` in pages small enough to be returned whole (`query.size` and `query.page`, pages counting from 0), check every response for `truncated: true` or a `truncation.omitted` list before adding it to a total (`aventure` §5), and state on the exhibit how many company records were read out of how many matched. Total with the host's code tool when it has one; with neither a shell nor a code tool, total small sets inline with the working shown, and report any figure that cannot be totaled from complete reads as not computed. The recipes are in `references/exhibit-recipes.md`.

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
- With a shell, clear every `--check` error and warning or state why a warning stands, render with `aventure research report pdf`, read each page, and return the Markdown file, the PDF, and the gaps.
- Without a shell (ChatGPT / hosted MCP), verify every table, chart, citation, and basis tag against Section 6 of `company-research-report/references/tables-and-visuals.md`, return the complete report and gaps directly, and note in the hand-off that local PDF rendering was not run there.
