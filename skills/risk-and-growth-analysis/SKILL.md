---
name: risk-and-growth-analysis
description: "Use only when asked for a joint risk and growth assessment of a company: company-specific risk factors with downside exposure and operating mitigants, and durable growth drivers, each traced through a causal chain with a sourced magnitude, time horizon, and the signal that would confirm or falsify it."
metadata:
  title: Risk and Growth Analysis
---

# Risk and Growth Analysis

The deliverable weighs a company's growth drivers against its structural risks, so a reader can judge whether the business compounds or breaks over a two-to-five-year horizon. Every driver and every risk is a causal chain with evidence.

## Inputs

- The subject: an aVenture URL or a name. The URL wins when both appear.
- Horizon (optional): the default is two to five years.
- Context (optional): the reader's decision and any facts the reader supplied. Facts the user supplies are claims to verify.

Before research, load the `aventure` and `aventure-cookbook` skills and apply Analyze Business Implications (`aventure-cookbook` §9). Read the subject with `getEntityLookup` (`format: "json"`), `listEntityFundraiseRounds`, `listEntityPersonAssociations`, `listEntitySimilarSummaries`, and `listNews`, then SEC filings (`lookupSecCompany` when the subject is public) and independent regulatory or trade reporting. Resolve the subject per `aventure-cookbook` §1.

## 1. Build Each Driver and Risk as a Causal Chain

Give every growth driver and every risk factor a specific name, such as "55% of revenue from three accounts" or "tariff exposure on imported cells", and four parts:
1. Mechanism: the operational, commercial, balance-sheet, or regulatory link that moves revenue or margin.
2. Magnitude and concentration: the share of revenue, capacity, cash flow, or customer pipeline exposed, with exact counts, percentages, or disclosed bounds; "not disclosed" when unavailable.
3. Time horizon: immediate (0-12 months), medium-term (1-3 years), or structural (3+ years).
4. Counter-force and verification signal: the operating mitigant and the residual risk it leaves, and the observable external event that would show the driver or risk accelerating.

## 2. Growth Driver Audit

Evaluate drivers across distinct engines, each with its own evidence:
- Core penetration and budget expansion: existing-account land-and-expand, higher utilization, regulatory mandates that force adoption.
- New product or vertical extension: cross-sell attach rate against the cost of building greenfield distribution.
- Capacity and supply-side expansion: new facility commissioning, customer qualification sign-off (for example a manufacturer's start of production), yield improvement.
- Inorganic growth and partnerships: disclosed backlog contribution, integration synergies against balance-sheet leverage.

Present a Growth Driver Matrix as a Markdown table:
`| Growth engine | Causal mechanism | Commercial proof to date | Binding bottleneck or prerequisite | Tracking KPI | Source |`

## 3. Risk Register

Examine five risk domains, weighted by company archetype (`LARGE_PRIVATE`, `EMERGING_PRIVATE`, `PUBLIC`, `SMALL_BUSINESS`):
1. Commercial and concentration: customer or program concentration, contract structure (fixed-price or cost-plus), churn, buyer capital-spending freezes.
2. Capital structure and liquidity: cash burn against disclosed financing runway, debt maturities, covenant triggers, preferred liquidation stack overhang.
3. Execution, yield, and supply chain: scaling defects, single-source components, tariff and export-control exposure, skilled-labor constraints.
4. Competitive and substitution: bundling by larger platforms or equipment makers, faster or cheaper alternatives, price compression.
5. Governance, regulatory, and key-person: founder or family succession, compliance and safety approvals, IP litigation, insider selling, control rights.

Present a Risk Register as a Markdown table:
`| Risk | Failure trigger and financial consequence | Timeframe | Current mitigant and residual exposure | Early-warning signal | Source |`

## 4. Write the Report

Date the report as `aventure-cookbook` §10 directs. Then:

1. Answer: three to five sentences on whether the evidence favors the growth drivers or the risks over the horizon, naming the driver and the risk that matter most.
2. Growth Driver Matrix.
3. Risk Register.
4. What would change this view: the dated signals that would move a driver or risk up, down, or off the list.
5. Gaps: figures that are unverified, with `not disclosed` apart from `not found`.

## Evidence Rules

- Apply `aventure-cookbook` §11 Evidence Rules.
## Writing Rules

- Write the report under `aventure-cookbook` §10 Write the Report.
- Name the mechanism and the exposure behind "macro headwinds", "AI tailwinds", and "rapid expansion", or leave them out.
