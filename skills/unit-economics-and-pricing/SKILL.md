---
name: unit-economics-and-pricing
description: "Use only when asked for a company's unit economics or pricing strategy: the revenue unit, gross margin structure, cost incidence, capital intensity, pricing architecture against named rivals, and sensitivity levers."
metadata:
  title: Unit Economics and Pricing
---

# Unit Economics and Pricing

The deliverable shows how a company captures value per defined customer, seat, unit, contract, or transaction, what it costs to deliver and retain that unit, and how its pricing compares with named alternatives.

## Inputs

- The subject: an aVenture URL or a name. The URL wins when both appear.
- Context (optional): the reader's decision and any facts the reader supplied. Facts the user supplies are claims to verify.

Before research, load the `aventure` and `aventure-cookbook` skills and apply Analyze Business Implications (`aventure-cookbook` §9). Read stored analysis with `getEntityLookup` (`format: "json"`), `listEntityResearchDetails`, and `getEntityResearch`, and inspect live pricing, documentation, terms, and public filings (`lookupSecCompany` when listed) before drawing conclusions. When primary seller dataroom exports (membership, point-of-sale, or billing rosters, published rate sheets, bank statements, and staff or coach schedules) are available for a private operating business, load `dataroom-financial-diligence` (specifically `references/pnl-and-revenue-reconciliation.md`) to triangulate bottoms-up realized revenue, gross-to-net merchant fees, and labor utilization.

## 1. Define the Economic Unit and Cost Incidence

Establish these four primitives before calculating or inferring any ratio:
1. Billing and recognition unit: seat per month, percentage take rate on GMV, dollars per kWh or per unit manufactured, annual platform license plus implementation fee, or a time-and-materials contract. Keep bookings, ARR run-rate, GMV, and GAAP recognized revenue separate.
2. Who pays and who uses: the procurement buyer and the daily operator; enterprise minimum commitments, volume tiering, multi-year escalators, and self-serve against sales-assisted friction.
3. Variable cost incidence: hosting, compute, or model inference per query; raw materials and bill-of-materials yield; field installation labor; implementation subsidies; payment and channel take rates.
4. Capital intensity and working capital: asset-light software against factory capex, inventory cycles, milestone-billed manufacturing, and hardware-leasing balance-sheet exposure. An equity fundraising round is financing, and it shows neither operating profitability nor capital efficiency.

## 2. Competitive Pricing and Value-Capture Matrix

Build a Markdown comparison table covering the subject and two to five direct rivals serving the same buyer job:
`| Vendor | Entry tier and price | Billing unit and escalator | Minimum commitment and contract | Free tier or trial | Hidden implementation and switching costs | Source |`

Where a private company gates pricing behind "Contact Sales", write `Not disclosed (sales-quoted)` and cite any disclosed ACV proxies, public procurement awards, or review-documented contract bands. ARPU and gross margin percentages come from sources, so a figure without one stays unknown.

## 3. Sensitivity and Margin Stress Tests

1. Gross margin: does scaling customer usage raise human onboarding, custom engineering, physical scrap rate, or third-party AI and cloud API cost in proportion to revenue?
2. Discount and churn pressure: what evidence exists of multi-year price locks, volume rebating, buyer concentration, or negative net dollar retention?
3. Operating leverage: which utilization, yield, automation, or self-serve mix threshold moves contribution margin materially up or down?

## 4. Write the Report

Date the report as `aventure-cookbook` §10 directs. Then:

1. Answer: three to five sentences on the economic mechanism, the margin structure, and the binding bottleneck.
2. Economic unit and cost structure table: `| Component | Observed figure or basis | Fixed or variable | Margin impact | Source |`
3. Commercial pricing architecture and the peer pricing matrix.
4. Retention, payback, capital intensity, and scaling, as a Markdown comparison table or a dated timeline.
5. Margin stress tests.
6. What would change this view: the dated signals that would move a margin or pricing judgment.
7. Gaps: `not disclosed` and `estimated` figures, labeled apart.

## Evidence Rules

- Apply `aventure-cookbook` §11 Evidence Rules.

## Writing Rules

- Write the report under `aventure-cookbook` §10 Write the Report.
