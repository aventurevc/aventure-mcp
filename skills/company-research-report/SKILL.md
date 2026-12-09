---
name: company-research-report
description: "Institutional investment-banking company and organization research workflow using aVenture structured records, multi-step chain-of-thought reasoning, bear-case red-teaming, archetype-specific analysis, dynamic comparison tables, and automated PDF report generation."
metadata:
  title: Company Research Report
---

# Company Research Report

Produce an institutional investment-banking research report on any company, startup, public issuer, or independent operating business. Use your own full reasoning budget and tokens over aVenture's structured JSON records before supplementing with external primary sources, and generate publication-grade comparison tables and visual PDF outputs automatically as a byproduct of the analysis.

Read `aventure` and `aventure-cookbook` first for authentication, identity resolution, visibility filters, and API/CLI/MCP projections. Load the three companion references in this skill before drafting:
- `references/archetypes.md` — tailoring depth and valuation/diligence lens to one of four company archetypes
- `references/reasoning-and-red-team.md` — 6-stage chain-of-thought protocol, bear-case falsification, and zero-hallucination accounting
- `references/tables-and-visuals.md` — dynamic Markdown tables, structured figures, and JSON payload schema for automated PDF rendering

## 1. Execution Mandate (Client Harness Reasoning + aVenture Grounding)

1. **Query aVenture first, requesting raw JSON (`format: "json"` in MCP, `--data --to-file <path>` in CLI for large payloads so nothing truncates).** Default text views summarize or clip large profiles; structured JSON exposes funding rounds, lead vs. participating investors, SEC/issuer valuation multiples (`marketMultiple`), research details, leadership tenure, similarity peers, and dated news.
2. **Respect payload envelopes with narrow parallel sub-reads.** Once `getEntityLookup` (or a confirmed `searchEntities` match followed by `getEntity`) resolves `entityId`, check `truncation` / `omitted` on large profiles and batch narrow sub-resource reads in parallel (`listEntityFundraiseRounds`, `listEntityPersonAssociations`, `listEntityResearchDetails`, `listEntitySimilarSummaries`—preferring bounded `size` such as `size=5`–`10` with cursor pagination rather than downloading unbounded pages on `listEntitySimilarEntities`—plus `listEntityRelationships`, `listEntityEmployeeCounts`, `getEntityResearch`, `listEntityResearchSnippets`, `listNews`, and `lookupSecCompany` for listed issuers).
3. **Verify primary filings and never substitute web fluff for structured facts.** Use web search and primary filings/vendor pages (`searchWeb`, `searchContent`, or client web tools) to verify SEC filings (including Form D, 10-K/10-Q, N-PORT mutual fund marks, state regulatory filings, and published terms of service), close dated disclosure gaps, and test rival claims on independent pages.
4. **Separate facts, calculations, deductions, and gaps.** Every number carries its currency, unit, period, denominator, as-of date, and source URL. Never invent revenue, ARR, margins, valuation multiples, headcount, or market share. Mark unverified or undisclosed figures explicitly in a Disclosure and Data Gaps register.

## 2. Six-Stage Deep Reasoning Protocol

Apply the full method detailed in `references/reasoning-and-red-team.md` before writing a single section of prose:

1. **Stage 1 — Disambiguate Subject & Operating Boundary:** Confirm legal entity, brand name, domicile vs. operating HQ, parent/subsidiary ownership, ticker (if listed), and founding date. Reject look-alike namesakes using website, HQ, and investor/filing evidence before collecting downstream facts.
2. **Stage 2 — Proprietary Data Audit:** Catalog every stored funding round (separating equity, debt, grants, secondary), lead/participating investor, leadership tenure, similarity peer, research detail (`monetary`, `percentage`, `numeric`), and dated news article in a working Evidence Ledger. Check existing stored research snippets as dated hypotheses to re-verify, never as settled truth.
3. **Stage 3 — Classify Archetype & Select Analytical Modules:** Assign the company to its primary archetype in `references/archetypes.md` (`LARGE_PRIVATE`, `EMERGING_PRIVATE`, `PUBLIC`, or `SMALL_BUSINESS`). Adapt section weighting, valuation framework, and comparable set accordingly.
4. **Stage 4 — Multi-Step Quantitative & Strategic Synthesis:** Execute cross-dimensional reasoning across Unit Economics & Capital Efficiency, Competitive Positioning & Porter's Five Forces, Market Structure & TAM/SAM/SOM Floor, Fundraising / Capital Structure Trajectory, and SWOT Cross-Actions. Build comparative peer tables where every row has aligned units and dates.
5. **Stage 5 — Adversarial Bear-Case Red-Team:** Explicitly construct the strongest falsifiable bear thesis ("What breaks this business?"), audit contradictions between company claims and independent sources (customer reviews, filings, regulatory dockets, competitor pricing), force a concrete **Red-Team Challenge Disposition** (`accepted` with revision, `rejected_with_evidence`, or `unresolved` with decision impact), and list 3-5 observable triggers that would reverse your verdict.
6. **Stage 6 — Dynamic Design & PDF Report Generation:** Emit structured Markdown tables, Porter's Five Forces scorecard, SWOT 2x2 matrix, typed figures (`COMPARISON`, `TIMELINE`, `FLOW`, `METRIC`), and verified numbered citations. Separate main-report decision exhibits from exhaustive verification/gap ledgers (appendices). Render an institutional PDF report automatically via `aventure research report pdf` (or assemble the JSON input per `references/tables-and-visuals.md`).

## 3. Standard Institutional Deliverable Outline

Adapt section emphasis per `references/archetypes.md`, keeping clear banking formatting:

1. **Header & Executive Verdict Banner** — Company, legal name, HQ, founded date, ticker/ownership, archetype badge, as-of date, 4–6 KPI strip metrics, and a sharp 4-sentence thesis: Core Verdict -> Economic Mechanism -> Binding Constraint / Catalyst -> Key Reversal Risk.
2. **Corporate Profile, Business Model & Offering Architecture** — Who pays, what job they buy, pricing/contract structure, operating assets vs. software/services, key leadership & governance table.
3. **Capital Structure, Funding History & Investor Quality** — Chronological round table (Date, Round, Amount, Post-Money Valuation, Instrument, Lead & Key Co-Investors, Source) or public capital structure / cash & debt profile / non-dilutive bootstrapping analysis.
4. **Market Structure, Demand Drivers & Sizing Anchor** — Explicit market boundary (buyer + job + geography), top-down vs. bottom-up buyer count & price arithmetic, and supply-side revenue floor.
5. **Competitive Landscape & Positioning Matrix** — Named direct peers table across 5+ standardized buyer axes (`Target Buyer`, `Delivery Model`, `Pricing / Unit`, `Disclosed Scale / Capital`, `Decisive Edge / Gap`), plus adjacent substitutes and status quo.
6. **Industry Attractiveness (Porter's Five Forces)** — Structured rating table (`LOW` / `MEDIUM` / `HIGH`, direction, decisive mechanism, cited proof).
7. **Unit Economics, Operating Leverage & Capital Intensity** — Value capture per buyer unit, variable vs. fixed cost structure, working capital / capex intensity, retention / payback dynamics, and explicit denominator disclosure.
8. **SWOT & Strategic Cross-Actions** — Evidence-backed 2x2 quadrants plus actionable S×O, S×T, W×O, W×T decisions.
9. **Adversarial Bear Case, Risk Matrix & Reversal Triggers** — Ranked risk register (Trigger, Exposure Mechanism, Financial Consequence, Time Horizon, Existing Mitigant vs. Residual Risk, Observable Early-Warning Signal).
10. **Disclosure Ledger & Data Gaps** — Unresolved items labeled `not disclosed`, `not found`, `conflicting`, or `not applicable` with exact remediation steps.
11. **Verified Sources** — Numbered `[1]..[N]` bibliography linking every number, date, role, and event to its primary record or read source.

## 4. Quality & Style Bar

- Write crisp, active, banker-grade prose without typography clutter: keep normal company names, product names, and financial terms in plain text (reserve inline backticks strictly for CLI commands, API field names, and schema keys), and run a final typo/spacing pass before emitting the report or PDF. Every claim with a number, date, title, customer, or transaction cites `[n]` inline and in the table cell.
- Never paste internal or staging REST endpoint URLs (`api.*.aventure.vc/v1/...`) into `## Sources`. Cite public entity profile URLs (`https://aventure.vc/companies/<slug>`), SEC EDGAR filings, and primary external URLs.
- Keep Markdown comparison tables compact (`<= 7` columns) and concise per cell so PDF columns never wrap awkwardly.
- Ban promotional padding ("well-positioned", "cutting-edge", "robust ecosystem", "game-changer", "deep-pocketed", "poised for explosive growth"). Replace every adjective with a measured count, rate, margin, multiple, or structural mechanism.
- For complete, deep reports requested by the user, do not artificialize length caps: prioritize decision-complete analytical depth, explicit quantitative tables, and thorough red-teaming while keeping every sentence high-signal and free of repetition.
