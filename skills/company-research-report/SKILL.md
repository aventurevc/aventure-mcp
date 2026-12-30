---
name: company-research-report
description: "Use for a research report on one company, startup, public issuer, or small business. Covers what it sells, who buys it, how it makes money, its funding, how it compares with rivals, and what could change the decision. For a focused investment thesis use investment-memo; for a person use person-investment-dossier; for a sector or theme use sector-research-report."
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
| `entities similar summary list --entity-id "<id>" --size 20` (`listEntitySimilarSummaries`) | Ranked peers, basic profile only | Free; the default for peer sets (`aventure-cookbook` §6) |
| `entities research get --entity-id "<id>"` (`getEntityResearch`) | The stored research record | Medium |
| `news list --owner-entity-id "<id>" --size 10` | Dated coverage, newest first | Small |
| `entities sec lookup` (`lookupSecCompany`) | Filing identity for a listed issuer | Small |

Then read primary sources: the company's pages, filings, regulators, and registries; `web search` finds them. Rules for stored funding rows, corrections, and the private-company evidence path are in `references/data-quality-and-evidence.md`; apply them before charting.

## 2. Reasoning passes

Before writing, confirm identity and reporting scope; check stored data against source documents; choose the company type in `references/archetypes.md` and set the `archetype` field in the report block; assess economics, market, competition, and funding; and test the conclusion against the strongest contrary evidence in `references/reasoning-and-red-team.md`. Write what the contrary evidence shows, what remains uncertain, and what would change the decision. Keep the company classification and challenge notes internal.

## 3. Lens skills

| Section | Lens skill | Status |
|---|---|---|
| Capital and funding | `fundraising-environment` | Mandatory for a private company |
| Market and demand | `market-sizing` | Mandatory when the report states a market size |
| Competitive position | `competitive-landscape` | Mandatory |
| Industry structure, SWOT, unit economics, risk | `porters-five-forces`, `swot-analysis`, `unit-economics-and-pricing`, `risk-and-growth-analysis` | Optional; without them, write the section from evidence in hand |

## 4. Outline

Sections are not numbered. Each says what it must establish and which exhibits belong in it, by chart type from the contract.

- **Report block and Key points.** The verdict names the conclusion and its main condition. Choose up to four sourced figures that best describe the company: total raised, latest valuation and date, revenue and period, employees and date, or, for a listed company, market capitalization and net debt. Key points add evidence the verdict does not state.
- **Business and customers.** Who pays, what they buy, what they pay, and how much depends on the largest customers. Include a titled table with leaders and their dates in each role.
- **Funding and investors.** What the company raised, when, and from whom. `COLUMN` of equity raised by year (stack debt and grants only as separate series); `LINE` with `scale: "LOG"` of valuation by date, tenders labeled; `BAR` of peers by total raised with the subject in `emphasis`; a titled table of rounds (Date, Round, Amount, Valuation after the round, Financing type, Lead investor, Source). Build the subject's and peers' charts from rounds checked under `references/data-quality-and-evidence.md`.
- **Valuation.** Include only when the report makes a valuation claim. Follow `comparables-and-valuation` for the evidence and calculations. Use `RANGE` to compare valuations calculated on the same basis, with one point per method and a `marker` for the reference price; show incompatible bases separately. Give dated inputs, sources, and limitations behind each range. For each enterprise value the report calculates, show the arithmetic in a table: a dated, sourced market capitalization, or shares outstanding on the stated date times a price from a retrievable historical quote or cited close; plus total debt with current and noncurrent finance-lease liabilities counted once, preferred stock, and noncontrolling interests; minus cash and short-term investments. Cite the filing line for each adjustment. Treat operating leases the same way for every peer and match the earnings denominator. If you cannot establish an input on a comparable basis, keep the peer as an operating comparison and omit its enterprise-value multiple. The report itself carries the inputs even when using the comparables workspace.
- **Market and demand.** Name the buyers, products, and geography covered. Show the figures and assumptions behind any estimate. A `SEGMENT` for a market split; a `BAR` for vendor share only where a source measures it.
- **How the company compares with rivals.** Show where each rival has an advantage. Use at most eight columns, for example Company, Buyer, How it sells, Price or unit, Size measure, Capital raised, Where it wins, Source. Compare total raised against valuations on the same basis in a `SCATTER` chart; show other bases separately.
- **Five Forces.** Use the report contract's table when this analysis is included.
- **Costs, margins, and returns.** State what each ratio measures. Use `WATERFALL` to show how one total becomes another, such as revenue to operating income; use `MATRIX` to show how purchase and sale assumptions change returns.
- **SWOT.** Use the report contract's four headings when this analysis is included.
- **Risks and what would change the decision.** Start with the most consequential risks. State what could happen, when, what it could cost, what could reduce the risk, and which event or measured change would alter the conclusion. Give a numerical threshold only when evidence supports it. Use a `TIMELINE` for relevant dated events.
- **Gaps.** Use `aventure-cookbook` §10 step 11 for unanswered questions that matter to the decision. Address material differences between sources beside the affected finding.
- **Sources.** One line per cited source in the contract's form.

Example of a valuation history exhibit built from stored rounds:

```exhibit
{ "id": "valuation-history", "title": "Valuation rose 12x between the 2021 and 2026 rounds", "subtitle": "Post-money valuation by round date, USD, log scale",
  "chart": { "type": "LINE", "valueFormat": "CURRENCY", "scale": "LOG",
    "series": [ { "name": "Post-money", "point": [ { "label": "2021-03", "value": 450000000 }, { "label": "2023-06", "value": 1900000000 }, { "label": "2026-03", "value": 5400000000 } ] } ] },
  "source": "aVenture funding records", "asOfDate": "2026-12",
  "note": "Rounds only; a 2026-09 tender at a higher reference value is excluded and discussed in the text." }
```

## 5. Quality bar and finish gate

- Every number carries currency, unit, period, as-of date, and a citation or basis tag. Funding is not revenue; an announcement is not a close.
- A reader can reproduce every calculated figure from the delivered answer: the enterprise-value bridges, the scoring table behind each weighted result, and each calculation's inputs appear in it (without a shell, as one compact cited input schedule). Never point to an appendix, attachment, or "complete report" that the same answer does not contain; a workspace or PDF supplements the answer and does not replace it.
- Cite each observed figure at the precision its source shows; label a derived figure as derived and cite each of its inputs; cite an authorized private document by document, date, tab, and page. Each citation resolves to its own source; never group several sources behind one link.
- Write under `aventure-cookbook` §10 Write the Report and apply §11 Evidence Rules. Each side heading states the paragraph's point.
- A cited source is a public page: `https://aventure.vc/companies/<slug>`, filings, and primary pages, never an API endpoint.
- With a shell, run `aventure research report pdf --input report.md --check --json` and clear every error and warning, or state in the report why a warning stands; render with `--out report.pdf --entity-slug <slug>` (add `--no-entity-exhibits` to keep cover metadata while skipping stored funding, leadership, peer, and fact exhibits), read each page (exhibits sit beside their text, no label is cut off, no table breaks mid-row), and return the Markdown file, the PDF, and the list of gaps.
- Without a shell (ChatGPT / hosted MCP), verify every table, chart, citation, and basis tag against Section 6 of `references/tables-and-visuals.md`, return the complete report and list of gaps directly, and note in the hand-off that local PDF rendering was not run there.
