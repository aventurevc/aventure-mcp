---
name: investment-memo
description: "Institutional investment committee (IC) memo workflow for private or public companies: falsifiable thesis, proprietary aVenture data audit, valuation/return framing, bear-case red-team, key milestones, and decision-complete tables."
metadata:
  title: Investment Memo
---

# Investment Memo

Produce an Investment Committee (IC) memorandum on a private startup, growth equity candidate, small-business acquisition, or public equity. Drive the investigation with multi-step chain-of-thought reasoning over aVenture structured JSON (`format: "json"` in MCP, `--data` in CLI) plus primary sources, and challenge every bullish premise with an adversarial bear case.

Load `company-research-report` and `aventure-cookbook` first for authentication, archetype classification, evidence tiers, and PDF generation.

## 1. Thesis Architecture

Open on page 1 with the exact date (`As of YYYY-MM-DD`), Archetype, Capital Profile, and a crisp **Falsifiable IC Thesis** following this causal grammar:
`<Company> can <specific economic outcome over stated horizon> because <evidenced unit/moat mechanism>, provided <binding milestone/condition>; <named rival, concentration, or structural failure mode> is what breaks it.`

Follow immediately with an **Executive Scorecard Table**:
`| Metric / Criterion | Observed Evidence | Implication for Thesis | Confidence / Basis | Source |`

## 2. Multi-Step Diligence Protocol

1. **Identity & Capital Stack Audit:** Resolve via `getEntityLookup` (`format: "json"`). Pull `listEntityFundraiseRounds`, `listEntityInvestors`, `listEntityPersonAssociations`, `listEntityResearchDetails`, and `listNews`. For public issuers, call `lookupSecCompany`. Reconcile every equity round, debt facility, grant, and preference-stack overhang; track lead investor conviction and follow-on participation across rounds.
2. **Product-Buyer-Economics Causal Chain:** Answer: What budget line pays for this? What measurable ROI or compliance requirement forces adoption vs. staying on status quo? Distinguish announced pilots, design partnerships, and LOIs from committed recurring or unit-margin revenue.
3. **Competitive Moat Stress Test:** Pull `listEntitySimilarEntities` and verify named direct rivals on their own sites. Map why incumbents cannot bundle the workflow away and quantify buyer switching costs (data migration, hardware tooling, qualification cycles, contracts).
4. **Valuation & Return Framing (Archetype-Adapted):**
   - `PUBLIC`: Show EV/LTM Revenue, EV/EBITDA, gross margin, SBC-adjusted FCF yield, net cash/debt, and peer multiple table from primary filings.
   - `LARGE_PRIVATE`: Compare latest disclosed post-money valuation against public peer multiples and implied revenue needed to justify a 2x-3x exit multiple; never fabricate private revenue.
   - `EMERGING_PRIVATE`: Assess team-wedge quality, implied cash runway from round timing and hiring pace, and commercial milestones needed to clear the next institutional round.
   - `SMALL_BUSINESS`: Frame cash-durability indicators, installed-base lock-in, single-site/key-person dependencies, and non-dilutive staying power. When underwriting an acquisition with a seller/broker dataroom, load `dataroom-financial-diligence` for bank-reconciled QoE, Baseline vs. Pro-Forma SDE separation, and deterministic DSCR / Levered IRR sensitivity tables.
5. **Adversarial Bear Case & Pre-Mortem:** Assume the investment lost 50%-100% of capital (or underperformed the index by 50%+) over 36 months. Write the three highest-probability failure paths with exact observable triggers.

## 3. Deliverable Outline

1. **IC verdict and up to four headline figures**
2. **Falsifiable Investment Thesis & What Must Be True** (3-5 falsifiable conditions table)
3. **Business Model, Offering Economics & Moat Durability**
4. **Capitalization History, Investor Quality & Governance Table**
5. **Competitive Benchmarking & Substitute Pressure Table**
6. **Bear Case Pre-Mortem & Thesis-Reversal Trigger Table**
7. **Diligence Checklist & Unresolved Data Gaps** (next 5 primary questions to ask management / founders)
8. **Verified Numbered Sources `[1]..[N]`**

Write the memo as the Markdown report file in the `company-research-report` skill, `references/tables-and-visuals.md`: titled tables and charts for each exhibit, checked and rendered to PDF with `aventure research report pdf`.
