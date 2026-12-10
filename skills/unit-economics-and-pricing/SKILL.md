---
name: unit-economics-and-pricing
description: "Deep company unit-economics and pricing strategy diligence: revenue unit, gross margin structure, cost incidence, capital intensity, pricing architecture against named rivals, and sensitivity levers."
metadata:
  title: Unit Economics and Pricing
---

# Unit Economics and Pricing

Evaluate how a company captures value per defined customer, seat, unit, contract, or transaction, what it costs to deliver and retain that unit, and how its commercial pricing compares directly with named alternatives.

Load `aventure` and `aventure-cookbook` first. Read existing stored analysis via `getEntityLookup` (`format: "json"`), `listEntityResearchDetails`, and `getEntityResearch`, and inspect live pricing, documentation, terms, and public filings (`lookupSecCompany` when listed) before drawing conclusions. When primary seller dataroom exports (membership/POS/billing rosters, published rate sheets, bank statements, and staff/coach schedules) are available for a private operating business, load `dataroom-financial-diligence` (specifically `references/pnl-and-revenue-reconciliation.md`) to triangulate bottoms-up realized revenue, gross-to-net merchant fees, and labor utilization.

## 1. Define the Economic Unit & Cost Incidence

Establish these four primitives before calculating or inferring any ratio:
1. **Billing & Recognition Unit:** Seat/month, % take rate on GMV, $/kWh or $/unit manufactured, annual platform license + implementation fee, or time-and-materials engineering contract. Keep bookings, ARR run-rate, GMV, and GAAP recognized revenue strictly separate.
2. **Who Pays vs. Who Uses:** Procurement buyer vs. daily operator; enterprise minimum commitments, volume tiering, multi-year escalators, and self-serve vs. sales-assisted friction.
3. **Variable Cost Incidence:** Hosting/compute/LLM inference per query, raw materials/copper/batteries/BOM yield, field installation labor, implementation subsidies, and payment/channel take rates.
4. **Capital Intensity & Working Capital:** Distinguish asset-light software from factory capex, inventory cycles, milestone-billed defense manufacturing, and hardware leasing balance-sheet exposure. Never treat equity fundraising rounds as operating profitability or capital efficiency.

## 2. Competitive Pricing & Value-Capture Matrix

Build a clean Markdown comparison table covering the subject alongside 2-5 direct rivals serving the same buyer job:
`| Vendor | Entry Tier & Price | Billing Unit / Escalator | Minimum Commitment / Contract | Free Tier / Trial | Hidden Implementation / Switching Costs | Source |`

Where private companies gate pricing behind "Contact Sales", state `Not disclosed (sales-quoted)` explicitly and cite any disclosed ACV proxies, public procurement awards, or review-documented contract bands — never invent SaaS ARPU or gross margin percentages.

## 3. Sensitivity & Margin-Trap Red-Team

1. **Gross Margin Trap Test:** Does scaling customer usage increase human onboarding, custom engineering, physical scrap rate, or third-party AI/cloud API cost proportionally with revenue?
2. **Discount & Churn Pressure:** What evidence exists of multi-year price locks, volume rebating, buyer concentration, or negative net dollar retention risks?
3. **Operating Leverage Inflection:** What concrete utilization, yield, automation, or self-serve mix threshold shifts contribution margin materially positive (or negative)?

## 4. Deliverable Outline

1. **As-Of Date & Executive Unit-Economics Summary** (economic mechanism, margin structure, binding bottleneck)
2. **Economic Unit & Cost Structure Table** (`Component | Observed Figure / Basis | Fixed vs. Variable | Margin Impact | Source`)
3. **Commercial Pricing Architecture & Peer Pricing Matrix**
4. **Retention, Payback, Capital Intensity & Scaling Flow** (include a `FLOW` or `COMPARISON` figure per `company-research-report`)
5. **Margin Stress Tests & Disclosure Gaps** (`not disclosed` vs. `estimated` explicitly labeled)
6. **Verified Sources `[1]..[N]`**
