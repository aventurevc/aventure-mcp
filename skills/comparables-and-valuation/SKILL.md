---
name: comparables-and-valuation
description: "Builds comparable-company and precedent-exit valuation analysis for private or public companies, distinguishing enterprise value, equity observations, and financing terms."
metadata:
  title: Comparables and Valuation
---

# Comparables and Valuation

## Why this skill is loaded

**The problem.** A valuation comparison can mix incompatible enterprise values, equity marks, and financing terms, or infer a round from an unsupported gross funding figure. Mid-task, look first at the work done: where does the problem show, and what produced it?

**The goal.** A sourced comparison that separates valuation bases and identifies the inputs and limitations of every estimate. Check the dated evidence and calculations before presenting it. Done means that result, not these steps performed.

**Always binding.** Keep enterprise value, equity observations, and SAFE caps distinct; use independently verified primary priced-round terms for round estimates (Phase 3 and `references/stage-dilution-waterfall.md` §4). These and every prohibition, stop condition, and proof requirement below bind whatever route you take. The steps are the default procedure for reaching the goal: skip only a read or check whose result cannot change what you do next, run every step that writes state or comes before an irreversible action as written, and when a step or tool falls short, say why and take another permitted route. Never route around a guard's refusal.

Load `references/stage-dilution-waterfall.md` before scoring peers or computing multiples.

## Inputs

- Subject: an aVenture URL, domain, or company name (URL wins when both appear).
- Investor lens (optional): `VC / Growth Equity` (default) or `M&A / PE Buyout`.
- Custom fitness weights (optional): defaults apply when omitted.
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
- **Public peers**: call `searchEntities` with `"typeOwnership": ["Public"]` plus the decomposed `"semanticQuery"` to identify and verify candidates. Defer financial figures until the snapshot is available.
- **Precedent M&A and IPO exits**: call `searchEntities` with `"operatingStatus": ["Acquired", "Acquired Subsidiary", "Closed (Acquihire)"]` plus `"semanticQuery"` for M&A exits, and `"typeOwnership": ["Public"]` with `"fundraiseActivity": { "round": ["IPO"] }` for recent listings, alongside `listEntityAcquisitions` on strategic acquirers and web search for disclosed transaction values.
- **Recency window rule**: start strictly with exits announced or completed in the last **3 years**. Expand to **5 years** ONLY when fewer than **5** usable disclosed exits exist in the 3-year window, and always weight recency highest (`references/stage-dilution-waterfall.md` §3).

### Financial, Valuation & Media Hydration
- Look up `getEntityComparablesSnapshot` through `aventure_help`. When available, call it through `aventure_read` with the subject and verified peer UUIDs in `entityId`, up to 25 per request. Use its valuation, funding, exit, and multiples data first. If the operation is unavailable or refused, continue with evidence already collected and report the missing figures. A missing tool is not permission to switch to individual reads.
- For the public subject and peers returned by the snapshot, supplement only figures that are missing or do not meet the required period or evidence standard. Use the relevant valuation, funding, acquisition, research detail, or revenue operation, or current filings and market data, with no more than six requests in flight. Leave an undated estimate out when the analysis needs dated, reported revenue. Never re-query a record omitted by the snapshot or switch paths after an authorization, entitlement, or service error.
- Fetch product and company screenshots for the subject and top peers with an unfiltered first-page `listContent` call (`ownerEntityId`, `page: 0`) so product views show real screenshots (and automatically trigger async screenshot capture whenever fewer than three usable screenshots exist).

## Phase 3: Deterministic Fitness Scoring, Multiples & Valuation Waterfall

Never eyeball averages or blend incompatible bases. Apply the deterministic rules in `references/stage-dilution-waterfall.md`:

1. **4-Factor Fitness Scoring**: score each candidate in `[0, 1]` on `productOverlap` (`0.35`), `buyerOverlap` (`0.30`), `gtmOverlap` (`0.20`), and `scaleProximity` (`0.15`), or apply user-supplied weight overrides. The workspace scorer takes no factor-weight override: when you use custom factor weights, compute each candidate's score yourself and keep the factor breakdown in chat. Normalize weights across active included comps (`w_i = score_i / sum`).
2. **Weighted Public Multiples**: display the fitness-weighted harmonic mean, arithmetic mean, and median for `EV/Revenue`, `EV/EBITDA`, and YoY revenue growth. Fitness weights measure similarity, not revenue; the harmonic mean is not an aggregate revenue-weighted ratio. Exclude non-positive valuation multiples, and exclude non-positive growth only from its harmonic mean; report inclusion and exclusion counts.
3. **Recency-Weighted Exits**: multiply each active exit's fitness score by its recency band (`0-1y: 1.00`, `1-2y: 0.75`, `2-3y: 0.55`, `3-5y fallback: 0.30`). Report the window used and separate exit EV from equity transaction values.
4. **Private valuation evidence**: distinguish reported or revenue-multiple-inferred EV, secondary and priced-round equity observations, and SAFE caps. Apply `references/stage-dilution-waterfall.md` §4 to independently verified primary priced-round terms and dated benchmark inputs. A snapshot's gross amount alone cannot establish primary proceeds. Aggregate only observations with compatible bases and label each estimate, source, date, and gap.

## Phase 4: ChatGPT Surface Output Contract

Keep the main thread scannable. Render valuation schedules in the workspace only if it shows a date and a basis for each value, keeps enterprise and equity values separate, and withholds estimates without verified inputs. Otherwise use Markdown tables for those schedules and omit unsupported figures from the verdict.

1. **Inline KPI Strip (Chat Thread)**: at most 4-5 compact figures — a range on a stated basis, fitness-weighted harmonic `EV/Revenue` (with arithmetic and median noted), active peer counts (private / public / exits), and the exit window (`3y` or `5y`). Follow with a 3-to-5-sentence verdict distinguishing public EV multiples, exit EV, equity marks, and SAFE caps.
2. **Interactive Embedded Workspace (`ui://aventure/comparables-workspace`) & Structured Tabs**:
   - Lead with visual facts in a low-density-feeling surface: call `aventure_workspace` with the subject's `slug`, `url`, or `entityId` and, when you have verified rows, `subject`, `privatePeer` (with verified logo URLs), `publicComp`, `exitComp`, and `fundraisingRound` (each round with its ISO `currency`); `method`, `asOfDate`, and `excludedId` choose how the benchmark is computed. The tool loads the valuation series and product screenshots itself and has no `timeSeries` or `productMedia` input, so present dated revenue, headcount, other charts, and extra screenshots in the chat reply with their sources.
   - Pass every scored candidate to the workspace as a `privatePeer`, `publicComp`, or `exitComp` row carrying its fitness in `fitnessFactor` (`productOverlap`, `buyerOverlap`, `gtmOverlap`, `scaleProximity`), `weight: 100`, and the figures you verified. With the default factor weights send the four Phase 3 scores; with custom factor weights send your computed score in all four fields. Rows you pass replace the workspace's own live peer group, so its weighted multiples match yours, except exit figures the reply names; give each `exitComp` row its `exitDate` and the date its figures describe as `asOfDate`; `peerEntityId` alone only adds candidates. Discovery relevance sets their initial slider (direct competitor 1.0, related 0.9, named 0.85, similar 0.80 to 0.89); live current private and public peers also use revenue scale, product, buyer, and pricing overlap, not your Phase 3 scores. Historical live peers use discovery relevance alone.
   - **Private Peers (Top 10)**: logo strip + ranked table by fitness score with stage, last round amount/date, dated revenue, valuation and its explicit basis, and click-to-inspect peer drawer.
   - **Public Comps**: interactive fitness-weight controls (`productOverlap`, `buyerOverlap`, `gtmOverlap`, `scaleProximity`), per-peer include/exclude toggles, EV, LTM/NTM revenue, EBITDA, `EV/Revenue`, `EV/EBITDA`, YoY growth, and the live harmonic / arithmetic / median summary bar.
   - **Exits (3y -> 5y)**: M&A and IPO deals with date (announcement vs. completion labeled), acquirer, exit EV, `EV/Revenue`, recency band, fitness score, and an explicit callout when auto-expanded to 5 years.
   - **Products & Sources/Gaps**: visual screenshot gallery with zoom preview, plus every cited aVenture record and external filing/article URL with as-of dates, excluded negative-EBITDA or non-positive multiples with counts, and undisclosed figures listed explicitly under Gaps.

## Evidence & Writing Rules

- Open with `"As of YYYY-MM-DD."` Every currency figure carries unit, period, and as-of date.
- Source ladder: regulatory filings and official investor-relations releases first; company primary pages second; established dated financial reporting third; labeled estimates fourth. Never cite search-results pages.
- Keep announcement and completion dates separate; never turn an undisclosed figure into zero.
- Never fabricate revenue, EBITDA, valuation, or exit prices; when no supported value is available, record the missing figure in Gaps.
