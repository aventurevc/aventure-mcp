# Checking the Company's Explanation

Test conflicting facts before adopting the company's explanation. Keep parent and subsidiary figures apart, distinguish funding from revenue, and leave unsupported figures unknown. These checks guide research; the report presents only the evidence and what it means for the decision.

---

## 1. Evidence Hierarchy & Zero-Hallucination Discipline

Rank sources strictly in order of evidentiary weight:

| Tier | Source Type | Valid Claims | Prohibited Uses |
|---|---|---|---|
| **1** | **Regulatory / Legal Filings & Official Registries** (SEC 10-K/Q/8-K/S-1, USASpending, FDA/FAA/DOE dockets, state corporate registries, USPTO, verified court filings) | Audited financials, backlog, debt covenants, legal ownership, risk factors, federal awards | Treating contract ceiling as booked annual revenue |
| **2** | **aVenture Structured Records & Primary Company Disclosures** (`getEntityLookup`, rounds, investor joins, research details, official pricing/docs/IR/changelog pages) | Product scope, disclosed pricing plans, headquarters, founding year, round dates/investors, published specs | Treating vendor marketing adjectives or old unverified snippets as proven outcomes |
| **3** | **Independent Reporting & Technical/Customer Benchmarks** (Established financial press, trade journals, dated engineering reviews, verified buyer communities) | Market reception, layoffs, plant delays, price hikes, competitive win/loss anecdotes | Copying syndicated PR Newswire press releases as independent confirmation |
| **4** | **Third-Party Aggregators & Industry Forecasts** (PitchBook/Crunchbase mirrors, SEO market-size blogs, automated headcount estimates) | Directional lead only; must label publisher and methodology limits | Never cite SEO "Market expected to hit $XXB by 2032" fluff as base-case TAM |

### Mandatory Epistemic Guardrails
- **Separate Epistemic Types Explicitly:** Distinguish **reported observation** (filed/audited number), **attributed claim** (vendor benchmark/target), **calculated bridge** (arithmetic from cited inputs with matching units/scope), **explicit assumption** (stated basis and sensitivity bounds), **analytical inference** (mechanism connecting observations), and **unknown** (`not_disclosed`, `not_found`, `not_applicable`, `conflicting`).
- **Funding != Revenue != Profitability:** Raising $500M proves investor appetite and dilution history, not positive unit economics or revenue scale.
- **Announcement != Completion & Reporting Perimeter Continuity:** Track signed/announced M&A, conditional credit/grant commitments, planned factories, and LOIs separately from closed financings and commissioned commercial lines. After material acquisitions (or divestitures), separate pre-deal standalone historicals from combined pro-forma figures so margin and growth series are never silently spliced.
- **Parent != Subsidiary / Product & Zero-VC != Bootstrapped:** Never assign parent-company revenue or balance sheet strength to a carved-out subsidiary or single product line without legal disclosure. Never equate "0 recorded VC rounds" with self-funded bootstrapping without checking company press releases and registries for private equity, search-fund, or strategic growth investments.
- **Unknown figures:** Follow `aventure-cookbook` §11 for research notes and §10 step 11 for what the reader needs to know. Use zero only when a source establishes it.

---

## 2. Checks Before Drafting

Keep the evidence and results of these checks in working notes:

### Check A — Identity & Scope Lock
- Verify exact legal name vs. DBA brand, headquarters vs. Delaware/Cayman registered domicile, active website, founding year, and current ownership status (independent, PE-owned, public, subsidiary).
- If search returns similarly named companies (e.g., same prefix in crypto, EU vs. US homonyms, defunct predecessor), document the exact disambiguating keys (domain, CEO/founders, HQ city, lead investors) and discard foreign records cleanly.

### Check B — Quantitative Consistency Cross-Check
- Reconcile total funding across individual round rows (`listEntityFundraiseRounds`): do cumulative tranches + debt/grants explain headline totals, or are there undisclosed bridge/extension rounds?
- Check headcount vs. footprint vs. revenue claims: does a 15-person software shop claiming "global enterprise dominance" match its team count and customer count? Does a hardware manufacturer with $500M raised show commensurate plant, equipment, and headcount scale?
- Align currencies, fiscal vs. calendar years (e.g., AeroVironment's Apr 30 fiscal year), LTM vs. NTM multiples, and gross vs. net revenue (especially for marketplaces/fintech).

### Check C — Causal Mechanism Audit
For every strategic strength or moat claim, force the 3-link causal chain:
1. **Claimed asset/capability** (e.g., high-speed automated flex circuit line, specialized marine winch certification, proprietary telemetry dataset) ->
2. **Observable buyer/economic effect** (lower unit BOM cost, sole-source spec lock-in, sub-week delivery, 95%+ net dollar retention) ->
3. **Why rivals cannot cheaply replicate within 24 months** (patent fence, regulatory recertification cycle, capex minimum, two-sided network liquidity).
If link #2 or #3 lacks concrete evidence, downgrade the claim from "moat" to "stated strategy / hypothesis."

### Check D — Competitive & Substitute Stress Test
- Identify at least 3 direct competitors AND at least 1 non-consumption / in-house status-quo substitute (e.g., customer building internally, Excel/manual shop, legacy wiring harnesses).
- Compare the subject on the specific dimensions buyers optimize (`Total Cost of Ownership`, `Switching Cost`, `Regulatory Compliance`, `Lead Time`, `Integration Depth`). Name where a rival demonstrably beats the subject.

---

## 3. Adversarial Bear-Case Red-Team Checklist

Test all five risks. Include only the ones that could change the decision in the report, and revise the verdict if the evidence changes it:

1. **Economics / Margin Trap:** What happens to gross margin if volume scales? (e.g., custom engineering services disguised as software SaaS; commodity input/tariff spike on fixed-price contracts; customer support labor scaling linearly with revenue).
2. **Customer / Channel Concentration:** Does losing 1–2 anchor OEMs, defense programs, or distribution partners cut revenue by >25% or strand dedicated capex?
3. **Incumbent Bundling / Platform Squeeze:** Can an adjacent $100B platform or OEM customer vertically integrate or ship a "good enough" free bundle?
4. **Financing / Balance Sheet Cliff:** When does cash runway tighten, debt mature, or preference stack create misaligned incentives between common founders and late-stage preferred holders?
5. **Execution / Regulatory / Key-Person Cliff:** Factory commissioning slippage, FDA/FAA/ITAR export restriction, cyber incident, or founder/sole-craftsman succession failure.

For the three to five toughest challenges, keep an internal **Red-Team Challenge Disposition**: the claim tested, the evidence for and against it, whether the evidence settles it, and what changed in the conclusion. When a challenge overturns or narrows a conclusion, revise that conclusion or figure directly. When evidence refutes the challenge, do not invent a dissenting conclusion.

## 4. What Goes in the Report

- Write the risks and what would change the decision under `company-research-report` §4. In a table, use What could happen, Likely effect, and What would change the decision; use a date or threshold where supported. Present the strongest competing explanation where it still matters, with the evidence that would distinguish it.
- Include material disagreements and unknowns under `aventure-cookbook` §10 step 11. Keep the challenge notes and search logs out of the report.
- For a private company, follow `data-quality-and-evidence.md` for filings, other primary sources, and what to do when they do not support the claim.
