# Company Archetype Tailoring Matrix

A seed-stage startup, a large listed company, a venture-backed manufacturer, and a family firm call for different evidence. Choose the company type before drafting and set the report block's `archetype` field. The categories and labels below guide research and figure selection; use the findings themselves for report headings and captions.

---

## Archetype 1: Large Established Private (`LARGE_PRIVATE`)

*Canonical profile: >$50M–$100M+ raised, growth-stage / late-stage VC or PE-backed, multi-product or industrial scale-up, significant commercial contracts or capex commitments, approaching IPO / M&A / structured credit inflection.*

- **Primary Diligence Question:** Can unit economics and cash conversion sustain scale without permanent external equity subsidy, and what is the credible path to liquidity (IPO readiness, strategic M&A, or profitable independence)?
- **Headline figures (up to four):** Equity and debt raised, latest valuation, reported revenue or contract value, facilities or capital spending, and employees. Name lead investors in the text or funding table.
- **Required modules:**
  - **Capital Stack & Dilution Analysis:** Reconcile primary equity rounds, venture debt, project finance, government grants/loans (e.g., DOE LPO, CHIPS), and strategic corporate investors (customers/suppliers on the cap table). Flag preference-stack overhang risk if valuation step-ups stalled or extensions occurred.
  - **Scaling Bottlenecks & Supply Chain Risk:** Audit manufacturing yield, factory build-out delays, working capital absorption, customer concentration (e.g., top-1–3 OEM/enterprise buyers), and multi-year take-or-pay vs. spot contract structures.
  - **Exit & Public Comp Benchmarking:** Map against listed sector peers on EV/Sales, EV/EBITDA, gross margin structure, and capital intensity (Capex / Revenue), even when private revenue is only bounded or partial.
- **Bear-Case Focus:** Capex overruns, customer concentration cancellation, gross-margin trap in physical/custom manufacturing, debt covenants, and down-round / structured-preference recapitalization risk.

---

## Archetype 2: Brand New Emerging Private (`EMERGING_PRIVATE`)

*Canonical profile: Founded within ~0–3 years, Pre-Seed / Seed / Series A, lean team, rapid product iteration, often sparse public financials and high name-collision risk.*

- **Primary Diligence Question:** Does the founder team possess an unfair wedge against incumbent bundling and rival funded startups, and is early buyer traction real commercial pull rather than subsidized pilots?
- **Headline figures (up to four):** Total funding, latest round size, founding year, team size, or price. Name the founders, lead investor, and intended buyers in the text where they matter.
- **Required modules:**
  - **Mandatory Disambiguation Audit:** Explicitly verify domain, legal entity, incorporation jurisdiction, founder LinkedIn/history, and accelerator/VC press releases to eliminate ticker, open-source, crypto, or homonymous company collisions before accepting a single external snippet.
  - **Founder-Market Fit & Technical Wedge:** Assess founders' exact prior shipping roles, domain tenure, patents/papers, and why incumbents (hyperscalers or ERP/category leaders) cannot simply add this feature as a checkbox within 12–18 months.
  - **PMF Quality & Pilot-to-Production Conversion:** Distinguish design partners, free pilots, hackathon/waitlist signups, and LOIs from paid multi-year production contracts. Inspect published pricing tiers or enterprise contract proxies.
  - **Implied Runway & Milestone Gate:** Estimate hiring velocity vs. disclosed seed/Series A capital to identify what concrete commercial proof point must exist before Series A/B raises.
- **Bear-Case Focus:** Thin wrapper / zero switching-cost exposure to foundation model or platform bundling, founder/team concentration risk, phantom traction (logo churn or non-paying pilots), and cash-out timing before institutional Series A bars.

---

## Archetype 3: Well Established Public (`PUBLIC`)

*Canonical profile: Listed equity on NYSE/NASDAQ or major global exchange, regular 10-K / 10-Q / 8-K SEC disclosures, consensus estimates, audited GAAP/IFRS statements, M&A and capital allocation track record.*

- **Primary Diligence Question:** What is the divergence between consensus market pricing (valuation multiples, margin trajectory, backlog conversion) and fundamental durable earning power, capital allocation ROIC, and competitive moat erosion?
- **Headline figures (up to four; use the `ticker` field for the ticker):** Market capitalization, enterprise value, revenue and growth over the past 12 months, operating or EBITDA margin, valuation multiples, and net cash or debt.
- **Required modules:**
  - **Mandatory SEC & Primary Filing Grounding:** Use `lookupSecCompany` and official EDGAR / IR releases as top-of-ladder sources for segment revenue mix, gross margin, R&D/SG&A leverage, SBC burden, free cash flow conversion, net debt/leverage ratio, backlog/book-to-bill, and 10-K Item 1A Risk Factors.
  - **Segment Disaggregation & M&A Bridge:** Break down consolidated revenue and operating income by operating segment and recent acquisitions; separate organic constant-currency growth from inorganic M&A roll-ups.
  - **Capital Allocation & ROIC Scorecard:** Evaluate multi-year ROIC vs. WACC proxy, buybacks/dividends vs. strategic M&A multiples, dilution from stock-based compensation, and activist/governance overhang.
  - **Listed Peer Multiple Table:** Compare directly against 3–6 listed pure-play peers on EV/NTM Revenue, EV/EBITDA, Gross Margin %, Operating Margin %, and 3-Yr Revenue CAGR.
- **Bear-Case Focus:** Multiple compression if organic growth decelerates, margin dilution from fixed-price contracts or M&A integration, customer concentration (e.g., U.S. DoD / single-agency budget cycles), and SBC-adjusted FCF yield illusion.

---

## Archetype 4: Well Established Tiny Small Business / Independent (`SMALL_BUSINESS`)

*Canonical profile: Multi-decade operating history (often 20–100+ years), zero or minimal venture capital, family-owned / founder-owned / search-fund or local industrial/services specialist, specialized physical/niche software moat, sparse press coverage.*

- **Primary Diligence Question:** How durable is the niche economic moat (regulatory certifications, installed base service revenue, switching friction, local monopoly/craft), and what are the succession, customer-concentration, and modernization risks?
- **Headline figures (up to four):** Years in business, facilities, customers or installations served, and other figures the evidence supports. State ownership, financing, and relevant certifications in prose when verified.
- **Required modules:**
  - **Absence-of-VC & Private Ownership Verification:** Never assume "0 recorded VC rounds" means bootstrapped or founder-owned without checking company announcements and corporate registries for private equity, growth-equity, MBO, or search-fund transactions. Regardless of ownership structure, never force hyper-growth SaaS expectations onto a profitable niche industrial/services business; score durability, normalized cash generation, installed-base lock-in, and aftermarket service/parts annuity instead.
  - **Alternative Primary Signal Triangulation:** Because 10-Ks and TechCrunch articles are scarce, pull operating signals from OSHA/EPA/Coast Guard/maritime or municipal filings, USASpending / SAM.gov federal & defense subcontracts, import/export trade bills, patent assignments, trade-association directories, local zoning/property footprints, and LinkedIn employee tenure/stability.
  - **Search-Fund / LBO / Strategic Add-On Readiness:** Evaluate succession risk (key-owner/family generation transition), single-site facility concentration, skilled-labor bottleneck, pricing power (custom engineered-to-order vs. commodity shop), and ERP/modernization upside. When a seller/broker dataroom is supplied (bank statements, P&L, POS/membership exports, payroll/schedules), hand financial QoE, Baseline vs. Pro-Forma SDE bridging, and acquisition financing / Levered IRR sensitivity modeling to `dataroom-financial-diligence`, which writes the report file for a private buyout.
- **Bear-Case Focus:** Key-person / generational succession cliff, single-plant physical disruption, cyclical end-market freeze (e.g., shipbuilding/capex cycle), top-customer concentration, and low-cost foreign fabrication substitution.
