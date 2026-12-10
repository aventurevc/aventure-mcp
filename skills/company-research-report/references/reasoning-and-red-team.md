# Multi-Step Chain-of-Thought & Bear-Case Red-Team Protocol

High-performing LLMs fail investment diligence not from fluency shortages, but from premature synthesis: locking onto the company's marketing narrative before testing conflicting facts, mixing parent/subsidiary scopes, conflating funding raised with revenue, or filling blank cells with industry averages. Follow this structured reasoning protocol cleanly before drafting final prose.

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
- **Unknown != Zero:** Clearly distinguish `Not disclosed (private company)` from `$0`, and `No evidence found in primary/aVenture sources` from proven non-existence.

---

## 2. Explicit Working Reasoning Sequence (Run Before Drafting)

Work through these checks internally in your reasoning trace (or scratch notes) prior to writing any report section:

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

Every report must dedicate rigorous analytical effort to breaking its own thesis. Test all five failure modes and include the highest-impact ones in the Risk Matrix and Executive Verdict:

1. **Economics / Margin Trap:** What happens to gross margin if volume scales? (e.g., custom engineering services disguised as software SaaS; commodity input/tariff spike on fixed-price contracts; customer support labor scaling linearly with revenue).
2. **Customer / Channel Concentration:** Does losing 1–2 anchor OEMs, defense programs, or distribution partners cut revenue by >25% or strand dedicated capex?
3. **Incumbent Bundling / Platform Squeeze:** Can an adjacent $100B platform or OEM customer vertically integrate or ship a "good enough" free bundle?
4. **Financing / Balance Sheet Cliff:** When does cash runway tighten, debt mature, or preference stack create misaligned incentives between common founders and late-stage preferred holders?
5. **Execution / Regulatory / Key-Person Cliff:** Factory commissioning slippage, FDA/FAA/ITAR export restriction, cyber incident, or founder/sole-craftsman succession failure.

Finish Stage 5 with an explicit **Red-Team Challenge Disposition** on the 3-5 toughest challenges (each recording `challengeId`, `affectedClaim`, `disposition: accepted | rejected_with_evidence | unresolved`, `revisionMade`, and `remainingDecisionImpact`) plus a **Falsification & Monitoring Table**: *Observable Signal -> Direction -> Threshold / Event -> Section/Thesis Reversal Consequence*. Do not invent a dissenting verdict when evidence refutes a challenge; conversely, whenever a challenge lands, explicitly revise the headline thesis or scope constraint rather than burying it in a caveat paragraph.

---

## 4. Where the reasoning lands in the report

- The Falsification & Monitoring Table is the body of the risk section: one row per observable signal with its direction, threshold, and the verdict it would reverse.
- Each Red-Team Challenge Disposition is a row of the same section; a challenge that landed also changes the verdict sentence or the affected figure, with the change stated.
- Unknowns from Check B and the Evidence Hierarchy become rows of the gaps register with status `not disclosed`, `not found`, `conflicting`, `not applicable`, or summary only.
- Evidence for a private company follows the ladder and read-status labels in `data-quality-and-evidence.md` in this folder; Tier 1 filings are replaced there by registries and the company's own primary pages.
