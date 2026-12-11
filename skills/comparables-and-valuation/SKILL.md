---
name: comparables-and-valuation
description: "Builds an investment-banking-grade comparables and valuation analysis for a private or public company: product/buyer/GTM decomposition, parallel 3-lane discovery of private peers, public comps, and 3-to-5-year exits, 4-factor fitness scoring, harmonic/arithmetic/median multiples, and a 4-rung valuation waterfall with ChatGPT surface output."
metadata:
  title: Comparables and Valuation
---

# Comparables and Valuation

Build a disciplined comparable-company and precedent-exit valuation for a target company in ChatGPT, Claude, or the `aventure` CLI. The workflow replaces naive `"<company> competitors"` searches with offering-level decomposition, three parallel discovery lanes, deterministic fitness-weighted multiples, and a transparent valuation waterfall.

Load the companion reference before scoring peers or computing multiples:
- `references/stage-dilution-waterfall.md` - deterministic equations for 4-factor fitness weights, weighted harmonic/arithmetic/median multiples, 3y-to-5y exit recency decay, the 4-rung valuation waterfall, and the plug-in slot for stage-based equity-issuance dilution tables.

## Inputs

- Subject: an aVenture URL, domain, or company name (URL wins when both appear).
- Investor lens (optional): `VC / Growth Equity` (default) or `M&A / PE Buyout`.
- Custom fitness weights or stage dilution overrides (optional): defaults apply when omitted.
- Reporting currency (optional): defaults to USD.

## Phase 1: Offerings, Target Buyer, GTM & Monetization Decomposition

Before searching for any peer, establish the subject's exact operating identity and decompose what it actually sells.

1. Pin the subject with `aventure_read` (`format: "json"`): call `getEntityLookup` when a URL, domain, or slug is supplied; otherwise call `searchEntities` with `"entityName"` to disambiguate candidates and read the confirmed id with `getEntity`.
2. In parallel, read the subject's product catalog and research context via `aventure_read`:
   - `listEntityProductServices` (active products, services, and technical modules)
   - `listEntityResearchDetails` (business model, pricing, unit economics, market positioning)
   - `listEntityResearchSnippets` (short structured extracts across product, buyer, and GTM)
   - `listEntityTexts` (canonical descriptions and summaries)
3. Write a four-line decomposition before Phase 2:
   - **Offerings**: concrete capabilities and delivery form (SaaS, API, marketplace, hardware, services).
   - **Target buyer**: purchasing role, company size band, and vertical.
   - **GTM & distribution**: self-serve PLG, inside sales, enterprise field sales, channel, or developer ecosystem.
   - **Monetization**: seat subscription, usage/consumption, take rate, transaction fee, or recurring services.

## Phase 2: Parallel 3-Lane Candidate Discovery & Hydration

Dispatch all three discovery lanes concurrently in one turn so private peers, public comps, and precedent exits are gathered together.

### Lane A: Named & Graph Peers
- Call `listEntityCompetitors` and `listEntitySimilarSummaries` (and `listEntitySimilarEntities` when similarity provenance is needed) on the subject's id.
- Treat returned rows as candidates to verify against the Phase 1 decomposition, never as an exhaustive list.

### Lane B: Unnamed & Emerging Challengers (Decomposed Offerings)
- Call `searchEntities` with `"semanticQuery"` written from the Phase 1 offerings, target buyer, and GTM motion (for example, `"usage-based API billing and metering software for B2B developer platforms"`).
- Run concurrent `searchWeb` (or host web search) using category, buyer-job, and architecture queries rather than `"<company> competitors"` alone, surfacing newly funded startups and category alternatives absent from static competitor lists.

### Lane C: Public Peers & Precedent Exits (3y -> 5y Window)
- **Public peers**: call `searchEntities` with `"typeOwnership": ["Public"]` plus the decomposed `"semanticQuery"`. Supplement with current filings or market data via web search for enterprise value, LTM/NTM revenue, EBITDA, and YoY revenue growth.
- **Precedent M&A and IPO exits**: call `searchEntities` with `"operatingStatus": ["Acquired", "Acquired Subsidiary", "Closed (Acquihire)"]` plus `"semanticQuery"` for M&A exits, and `"typeOwnership": ["Public"]` with `"fundraiseActivity": { "round": ["IPO"] }` for recent listings, alongside `listEntityAcquisitions` on strategic acquirers and web search for disclosed transaction values.
- **Recency window rule**: start strictly with exits announced or completed in the last **3 years**. Expand to **5 years** ONLY when fewer than **5** usable disclosed exits exist in the 3-year window, and always weight recency highest (`references/stage-dilution-waterfall.md` §3).

### Financial, Valuation & Media Hydration
- Hydrate known peer IDs first with `lookupEntityBatch` (`POST /v1/entities/lookup-batch`), then fan out in bounded parallel batches (concurrency 6) across `listEntityValuations`, `listEntityFundraiseRounds`, `listEntityAcquisitions`, `listEntityResearchDetails`, and `getEntityRevenueEstimate` only for omitted or truncated fields.
- Fetch product and company screenshots for the subject and top peers with an unfiltered first-page `listContent` call (`ownerEntityId`, `page: 0`) so product views show real screenshots (and automatically trigger async screenshot capture whenever fewer than three usable screenshots exist).

## Phase 3: Deterministic Fitness Scoring, Multiples & Valuation Waterfall

Never eyeball averages or blend incompatible bases. Apply the deterministic rules in `references/stage-dilution-waterfall.md`:

1. **4-Factor Fitness Scoring**: score each candidate in `[0, 1]` on `productOverlap` (`0.35`), `buyerOverlap` (`0.30`), `gtmOverlap` (`0.20`), and `scaleProximity` (`0.15`), or apply user-supplied weight overrides. Normalize weights across active included comps (`w_i = score_i / sum`).
2. **Weighted Public Multiples**: compute and display ALL THREE statistics — **fitness-weighted harmonic mean**, **fitness-weighted arithmetic mean**, and **fitness-weighted median** — for `EV/Revenue` (`P/S`), `EV/EBITDA`, and `YoY Revenue Growth`. Lead valuation benchmarking with the **weighted harmonic mean** (which prevents high-multiple outliers from inflating implied value). Exclude non-positive multiples cleanly from `EV/Revenue` and `EV/EBITDA` (for example, negative EBITDA) and skip non-positive growth rates in harmonic mean while reporting `includedCount` and `excludedCount`.
3. **Recency-Weighted Exits**: multiply each active exit's fitness score by its recency band (`0-1y: 1.00`, `1-2y: 0.75`, `2-3y: 0.55`, `3-5y fallback: 0.30`). Report whether the `3y` or `5y` window was used, along with fitness-and-recency weighted average exit EV and EV/Revenue.
4. **4-Rung Private Valuation Waterfall**: resolve every private peer (and the subject when unpriced) in strict priority order:
   1. `REPORTED_EV` — disclosed enterprise value or secondary mark.
   2. `LAST_ROUND_POST_MONEY` — disclosed priced-round post-money valuation.
   3. `STAGE_DILUTION_INFERRED` — latest round amount divided by the pluggable stage-median equity dilution fraction (`references/stage-dilution-waterfall.md` §4).
   4. `REVENUE_MULTIPLE_INFERRED` — peer revenue multiplied by the active fitness-weighted harmonic `EV/Revenue` benchmark.
   Tag every row with its exact `valuationBasis` and compute the fitness-weighted category average valuation across valued private peers.

## Phase 4: ChatGPT Surface Output Contract

Keep the main thread scannable and place full schedules in structured tabs (or matching Markdown sections when rendering plain text):

1. **Inline KPI Strip (Chat Thread)**: at most 4-5 compact figures — implied valuation range, fitness-weighted harmonic `EV/Revenue` (with arithmetic and median noted), active peer counts (private / public / exits), exit window (`3y` or `5y`), and dominant `valuationBasis`. Follow with a 3-to-5-sentence valuation verdict citing the spread between public multiples, precedent exits, and private peer marks.
2. **Interactive Embedded Workspace (`ui://aventure/comparables-workspace`) & Structured Tabs**:
   - Lead with visual facts in a low-density-feeling surface: populate `subject`, `privatePeer` (with verified logo URLs), `publicComp`, `exitComp`, `timeSeries` (dated revenue, valuation, funding, and headcount series for inline charts), and `productMedia` (captured screenshots from `listContent` with captions and source links).
   - **Private Peers (Top 10)**: logo strip + ranked table by fitness score with stage, last round amount/date, revenue (dated), implied EV, `valuationBasis`, and click-to-inspect peer drawer.
   - **Public Comps**: interactive fitness-weight controls (`productOverlap`, `buyerOverlap`, `gtmOverlap`, `scaleProximity`), per-peer include/exclude toggles, EV, LTM/NTM revenue, EBITDA, `EV/Revenue`, `EV/EBITDA`, YoY growth, and the live harmonic / arithmetic / median summary bar.
   - **Exits (3y -> 5y)**: M&A and IPO deals with date (announcement vs. completion labeled), acquirer, exit EV, `EV/Revenue`, recency band, fitness score, and an explicit callout when auto-expanded to 5 years.
   - **Products & Sources/Gaps**: visual screenshot gallery with zoom preview, plus every cited aVenture record and external filing/article URL with as-of dates, excluded negative-EBITDA or non-positive multiples with counts, and undisclosed figures listed explicitly under Gaps.

## Evidence & Writing Rules

- Open with `"As of YYYY-MM-DD."` Every currency figure carries unit, period, and as-of date.
- Source ladder: regulatory filings and official investor-relations releases first; company primary pages second; established dated financial reporting third; labeled estimates fourth. Never cite search-results pages.
- Keep announcement and completion dates separate; never turn an undisclosed figure into zero.
- Never fabricate revenue, EBITDA, valuation, or exit prices; if all four waterfall rungs lack data, tag the peer `UNAVAILABLE` and record the missing figure in Gaps.
