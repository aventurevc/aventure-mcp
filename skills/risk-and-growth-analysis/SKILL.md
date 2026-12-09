---
name: risk-and-growth-analysis
description: "Joint diligence framework for company risk factors, downside exposure, operating mitigants, and durable growth drivers with quantitative causal chains and falsification signals."
metadata:
  title: Risk and Growth Analysis
---

# Risk and Growth Analysis

Assess the asymmetric upside catalysts (growth drivers) and structural downside vectors (risk factors) determining whether a business compounds or breaks over a 2-5 year horizon.

Load `aventure` and `aventure-cookbook` first. Ground every item in `getEntityLookup` (`format: "json"`), `listEntityFundraiseRounds`, `listEntityPersonAssociations`, `listEntitySimilarEntities`, `listNews`, SEC filings (`lookupSecCompany` when public), and independent regulatory or trade reporting.

## 1. Causal Discipline for Drivers & Risks

Ban vague bullets ("macro headwinds", "AI tailwinds", "rapid expansion"). Force every growth driver and every risk factor through a concrete 4-part causal chain:
1. **Mechanism:** Exactly what operational, commercial, balance-sheet, or regulatory link causes revenue or margin to rise or fall?
2. **Magnitude & Concentration:** What share of revenue, capacity, cash flow, or customer pipeline is exposed? Cite exact counts, percentages, or disclosed bounds (`not disclosed` when unavailable).
3. **Time Horizon & Probability Drivers:** Immediate (0-12 months), medium-term (1-3 years), or structural (3+ years).
4. **Counter-Force / Verification Signal:** What operating mitigant exists (and what residual risk remains), and which observable external event confirms whether the driver or risk is accelerating?

## 2. Growth Driver Audit

Evaluate drivers across distinct engines rather than repeating product headlines:
- **Core Penetration / Budget Expansion:** Existing-account land-and-expand, higher utilization, regulatory mandates forcing adoption.
- **New Product / Vertical Extension:** Cross-sell attach rate vs. greenfield distribution build-out costs.
- **Capacity / Supply-Side Unlock:** New facility commissioning, qualification sign-off (e.g., OEM SOP, defense LRIP-to-FRP transition), automated yield improvement.
- **Inorganic M&A / Strategic Partnerships:** Disclosed backlog contribution, integration synergies vs. balance-sheet leverage.

Present a **Growth Driver Matrix**:
`| Growth Engine | Causal Mechanism | Commercial Proof to Date | Binding Bottleneck / Prerequisite | Tracking KPI | Source |`

## 3. Adversarial Risk Register

Systematically interrogate five risk domains, weighting by company archetype (`LARGE_PRIVATE`, `EMERGING_PRIVATE`, `PUBLIC`, `SMALL_BUSINESS`):
1. **Commercial & Concentration Risk:** Customer/program concentration, contract structure (fixed-price vs. cost-plus), churn or buyer capex freezes.
2. **Capital Structure & Liquidity Risk:** Cash burn vs. disclosed financing runway, maturity walls, covenant triggers, preferred liquidation stack overhang.
3. **Execution, Yield & Supply Chain Risk:** Factory scaling defects, single-source component bottlenecks, tariff/export control exposure (ITAR/EAR), skilled labor constraints.
4. **Competitive & Substitution Risk:** Hyperscaler/OEM bundling, faster/cheaper architectural alternatives, price compression.
5. **Governance, Regulatory & Key-Person Risk:** Founder/family succession, compliance/safety approvals, IP litigation, insider selling or governance control.

Present a **Risk Exposure & Mitigant Register**:
`| Risk Vector | Failure Trigger & Financial Consequence | Timeframe | Current Mitigant & Residual Exposure | Observable Early-Warning Signal | Source |`

## 4. Net Asymmetry Synthesis & Gaps

Close with a concise balance table weighing **Top 3 Structural Catalysts vs. Top 3 Thesis-Breaking Risks**, followed by a **Disclosure & Data Gaps** ledger listing unverified figures (`not disclosed` vs. `not found`) and **Verified Sources `[1]..[N]`**.
