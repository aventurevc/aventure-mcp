---
name: company-research-report
description: "Produces a company research report as one Markdown file that renders to a designed PDF: a verdict and key points on page one, charts and comparable tables built from aVenture funding, people, and peer records, a risk section with observable reversal triggers, and a gaps register. Use when asked for a research report, initiation, diligence write-up, or investment memo on a company, startup, public issuer, or small business. For a person use person-investment-dossier; for a sector or theme use sector-research-report."
metadata:
  title: Company Research Report
---

# Company Research Report

The reader decides whether to invest in, lend to, buy from, or compete with one company. Read `aventure` and `aventure-cookbook` first for sign-in, identity, and visibility filters, and read `references/tables-and-visuals.md` before drafting; this file never restates its schema. With a local shell, the deliverable is one Markdown file written to the report contract (`references/tables-and-visuals.md` Sections 1-5), checked with `aventure research report pdf --input report.md --check --json`, rendered to PDF, and inspected page by page. Without a shell (ChatGPT or another hosted MCP client), call `research_company` first when offered (or `open_research_workspace` when the Desktop workspace is available) so the user sees the interactive company research card; then run additional aVenture reads through `aventure_read` (using the parenthesized operation IDs below; for a row that gives only a CLI command, find its operation with `aventure_help`, `aventure` §2) and deliver the complete report and exhibits directly under Section 6 of `references/tables-and-visuals.md`.

## 1. Read plan: aVenture first, then primary sources

For a private business bought from a seller's data room (bank statements, the seller's P&L, billing exports, staff schedules), load `dataroom-financial-diligence`: it rebuilds earnings from cash, models the financing, and writes this same report file.

Resolve the company once, confirm identity (name, website, headquarters, founding year) before using any record, then read in parallel. With a shell, save large results with `--to-file <path>` and total them with a script or spreadsheet; in hosted MCP without a shell, read structured JSON (`format: "json"`), check each response for `truncated: true` before totaling (`aventure` §5), and compute totals with the host's code tool or inline with the working shown. Every derived number is stated as derived.

| Read | Returns | Size and cost |
|---|---|---|
| `entities lookup-exact get --url "<aventure.vc URL, website, or slug>"` (`getEntityLookup`) | Full profile: description, headquarters, rounds, people, news, research | Tens of KB; one profile view |
| `entities search --entity-name "<name>"` (`searchEntities`) | Candidate records; can return full profiles | Read identity fields first to reject namesakes |
| `entities fundraise-rounds list --entity-id "<id>"` | One row per stored round: date, stage, amount, currency, valuation, multiple | Small; the source for every funding chart |
| `entities fundraise-investor-joins list --entity-id "<id>" --round "<label>"` | Investors in one round | Small |
| `entities people list --entity-id "<id>" --is-current true` | Current leaders; `--is-current false` for former | Small |
| `entities research-details list --entity-id "<id>"` | Dated figures such as revenue estimates and employees, with confidence | Small |
| `entities employee-counts list --entity-id "<id>"` | Headcount over time, newest first | Small; often two points |
| `entities research-snippets list --entity-id "<id>"` | Stored narrative hypotheses with cited pages | Small; verify against the page |
| `entities relationships list --entity-id "<id>" --type competitor --size 100` | Curated rivals, mixed quality | Default page is 20 |
| `entities similar summary list --entity-id "<id>" --size 20` (`listEntitySimilarSummaries`) | Ranked peers, basic profile only | Free; prefer it to `entities similar list`, which embeds each peer's full record (about 50 KB per peer) |
| `entities research get --entity-id "<id>"` (`getEntityResearch`) | The stored research record | Medium |
| `news list --owner-entity-id "<id>" --size 10` | Dated coverage, newest first | Small |
| `entities sec lookup` (`lookupSecCompany`) | Filing identity for a listed issuer | Small |

Then read primary sources: the company's pages, filings, regulators, and registries; `web search` finds them. Rules for stored funding rows, corrections, and the private-company evidence path are in `references/data-quality-and-evidence.md`; apply them before charting.

## 2. Reasoning passes

Run the six stages in `references/reasoning-and-red-team.md` before writing: lock identity and scope; audit the stored data; choose the archetype in `references/archetypes.md` (`LARGE_PRIVATE`, `EMERGING_PRIVATE`, `PUBLIC`, `SMALL_BUSINESS`) and set the `archetype` field; synthesize economics, market, competition, and capital; red-team the thesis and record each challenge's disposition; then write. The red-team result becomes the risk section and its reversal triggers.

## 3. Lens skills

| Section | Lens skill | Status |
|---|---|---|
| Capital and funding | `fundraising-environment` | Mandatory for a private company |
| Market and demand | `market-sizing` | Mandatory when the report states a market size; otherwise the section says no size is stated and why |
| Competitive position | `competitive-landscape` | Mandatory |
| Industry structure, SWOT, unit economics, risk | `porters-five-forces`, `swot-analysis`, `unit-economics-and-pricing`, `risk-and-growth-analysis` | Optional; without them, write the section from evidence in hand |

## 4. Outline

Sections are not numbered. Each says what it must establish and which exhibits belong in it, by chart type from the contract.

- **Report block and Key points.** The verdict names the conclusion and its main condition. The headline figures are the four sourced numbers that size the subject for its archetype, each with its basis in the note: total raised, last valuation with date, revenue with period, headcount with date, and for a public issuer market cap and net debt. When the record lacks one of these, use another sourced number that sizes the subject or print fewer than four; never fill a slot with a number no source supports. Key points add evidence the verdict does not state.
- **Business and customers.** Who pays, for what job, at what price, and how concentrated the buyers are. A titled table of leaders with tenure.
- **Capital and funding.** What the company raised, from whom, and what the record cannot show. `COLUMN` of equity raised by year (stack debt and grants only as separate series); `LINE` with `scale: "LOG"` of valuation by date, tenders labeled; `BAR` of peers by total raised with the subject in `emphasis`; a titled table of rounds (Date, Round, Amount, Post-Money, Instrument, Lead, Source). Built from `entities fundraise-rounds list`; the peer bars from the peers' round lists.
- **Valuation.** Include only when the report makes a valuation claim. Follow `comparables-and-valuation` for the evidence and calculation basis. Keep enterprise values, priced-round and secondary equity observations, and SAFE caps distinct; bridge enterprise and equity values only with sourced adjustments. Use a `RANGE` football field only for comparable bases, with one point per method and a `marker` for the reference price; show incompatible bases separately. Provide a table of dated inputs, sources, and limitations behind each range. Bridge every enterprise value the report calculates, for the subject or a public peer, in a table with one bridge item per row: a dated, sourced market capitalization, or a labeled point-in-time share count times a price from a retrievable historical quote or a cited dated close; plus total debt with current and noncurrent finance-lease liabilities counted once, preferred stock, and noncontrolling interests; minus cash and short-term investments; each tied to its filing line. Treat operating leases the same way for every peer and match the earnings denominator. When an input cannot be sourced or reconciled (a price with no retrievable quote, a balance sheet that predates a material acquisition), keep the peer as an operating comparison and omit its EV multiple. For a company report, the comparables workspace supplements the report; the report itself carries the input schedule.
- **Market and demand.** The boundary sentence, the input ledger, and what is measured versus modeled. A `SEGMENT` for a market split; a `BAR` for vendor share only where a source measures it.
- **Competitive position.** Where the subject wins and where a named rival beats it. A comparable table (Company, Buyer, Delivery, Price or Unit, Scale, Capital, Edge or Gap) of at most eight columns; `SCATTER` of total raised against valuations on one named basis; show other valuation bases separately.
- **Industry structure.** A Five Forces table in the form the contract names, when the lens runs.
- **Economics.** Value per buyer unit, cost structure, capital intensity, and the denominator of every ratio. A `WATERFALL` for any bridge (revenue to operating result, reported to adjusted). A `MATRIX` for any return claim, with entry and exit assumptions stated.
- **Strengths and weaknesses.** A SWOT section in the contract's form when the lens runs.
- **Risks and reversal triggers.** Ranked risks with mechanism, financial consequence, horizon, mitigant, and the observable signal and threshold that would reverse the verdict. Record each red-team challenge as accepted, rejected with evidence, or unresolved, with the revision it forced. A `TIMELINE` figure for dated catalysts.
- **Gaps and corrections.** Each missing, conflicting, summary-only, or corrected item with its status and what would close it.
- **Sources.** One line per source in the contract's form; mark a source `summary only` when the page itself was not read.

Example of a valuation history exhibit built from stored rounds:

```exhibit
{ "id": "valuation-history", "title": "Valuation rose 12x between the 2021 and 2026 rounds", "subtitle": "Post-money valuation by round date, USD, log scale",
  "chart": { "type": "LINE", "valueFormat": "CURRENCY", "scale": "LOG",
    "series": [ { "name": "Post-money", "point": [ { "label": "2021-03", "value": 450000000 }, { "label": "2023-06", "value": 1900000000 }, { "label": "2026-03", "value": 5400000000 } ] } ] },
  "source": "aVenture funding records", "asOfDate": "2026-12",
  "note": "Rounds only; a 2026-09 tender at a higher reference value is excluded and discussed in the text." }
```

## 5. Quality bar and finish gate

- Every number carries currency, unit, period, as-of date, and a citation or basis tag. Funding is not revenue; an announcement is not a close; unknown is not zero.
- A reader can reproduce every calculated figure from the delivered answer: the enterprise-value bridges, the scoring table behind each weighted result, and each calculation's inputs appear in it (without a shell, as one compact cited input schedule). Never point to an appendix, attachment, or "complete report" that the same answer does not contain; a workspace or PDF supplements the answer and does not replace it.
- Cite each observed figure at the precision its source shows; label a derived figure as derived and cite each of its inputs; cite an authorized private document by document, date, tab, and page. Each citation resolves to its own source; never group several sources behind one link.
- Write plain nouns and measured facts. Each side heading states the paragraph's point.
- Write for the reader, not about the research: say what is on record and what is not disclosed, and never narrate rows, hits, probes, searches, or "this run" in the body. State method once, in the gaps section.
- A cited source is a public page: `https://aventure.vc/companies/<slug>`, filings, and primary pages, never an API endpoint.
- With a shell, run `aventure research report pdf --input report.md --check --json` and clear every error and warning, or state in the report why a warning stands; render with `--out report.pdf --entity-slug <slug>` (add `--no-entity-exhibits` to keep cover metadata while skipping stored funding, leadership, peer, and fact exhibits), read each page (exhibits sit beside their text, no label is cut off, no table breaks mid-row), and return the Markdown file, the PDF, and the list of gaps.
- Without a shell (ChatGPT / hosted MCP), verify every table, chart, citation, and basis tag against Section 6 of `references/tables-and-visuals.md`, return the complete report and list of gaps directly, and note in the hand-off that local PDF rendering was not run there.
