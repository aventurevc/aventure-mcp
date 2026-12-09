---
name: person-investment-dossier
description: Produce an institutional Investment Banking or Venture Capital executive diligence dossier on an individual executive, founder, operator, or investor across any archetype (Large Established Private, Brand-New Emerging Private, Established Public, or Tiny/Micro SMB) with counterfactual attribution, sector-peer benchmarks, SEC/court forensics, a standalone Negative-Proof Ledger, Updateable Evidence Triggers, and off-list kill-signal reference probes.
---

# Investment Banking People Dossier

Author an institutional Investment Committee (IC) dossier for the focal person and transaction lens. Preserve exact entity archetype discipline, verify every claim against primary filings or court dockets before relying on graph metadata or press, separate personal agency from co-founders and macro cycles, never fabricate missing metrics, and maintain strict IC voice (never embed internal database-update offers inside the deliverable).

## Non-Negotiable Quality Standards

1. **Multi-Source Reconciliation & Exact Filing Freshness**: Cross-check SEC EDGAR (`index.json` + exact HTML/XML filenames — never guess `defa14a` vs `def14a` or `-index.html` vs `-index.htm`), SEC IAPD API, FINRA BrokerCheck API, state/federal court dockets and mirrors, state corporate registries, IRS Form 990s, SBA PPP, official product ToS/Privacy pages, and aVenture structured data. For public or registered entities, **always inspect the latest interim Form 10-Q, Form 8-K, or Form ADV amendment** after reading annual reports so resolved matters (OFAC No Action Letters, voting control dropping below 50%, director independence changes) are never reported from stale FY filings.
2. **Evidence Handling & Complete Spill Recovery**: When any CLI/MCP command spills large output to an `aventure-output-*.json` file named by the tool envelope, read the full payload or its `.readable.txt` view before concluding fields are missing.
3. **Zero Unverified Aggregator / Wiki / Internal-Only Proof**: Use aVenture graph endpoints to discover entities, roles, co-investors, and discrepancies quickly; upgrade every citeable fact to a primary filing, official company release, court order, or verified registry URL wherever one exists. Never cite Wikipedia or scraped B2B directories (`skydo`, `theorg`, `neuron`, `FormDSignal`, `Superbay`, `Zero G Talent`, `cointime`, `Equilar`, `Tracxn`) as primary proof when filings exist, strip all tracking parameters (`?utm_source=...`), verify zero uncited numbers, and double-check all Markdown links and table syntax.
4. **Epistemic Discipline**: Missing private figures stay `Not disclosed` or `Not verified`. Never invent revenue, AUM, retention, or valuation extrapolations; use explicitly labeled parameterized hurdles (`E7-A`) instead.

## Six-Pass Diligence Workflow

Follow [`references/archetype-playbooks.md`](references/archetype-playbooks.md) for archetype-specific underwriting focus and [`references/adversarial-diligence.md`](references/adversarial-diligence.md) for registry queries, mirror cascades, and red-team stress tests.

1. **Pass 1 — Canonical Identity, Homonyms & Archetype Lock**: Establish full legal name, middle initial, age/birth year, education, CRD/CIK numbers, current and prior legal entity names, and transaction lens. Explicitly list excluded namesakes (spelling variants and registry hits) in Pass 5's ledger. Select exactly one focal archetype (`A: Large Established Private`, `B: Brand-New Emerging Private`, `C: Established Public`, or `D: Tiny / Micro SMB`).
2. **Pass 2 — Chronology & Counterfactual Tenure Attribution (`Exhibit E2`)**: Reconstruct exact tenure windows (`YYYY-MM` to `YYYY-MM`). Document inherited baseline (`scale at entry -> scale at exit`), verify title accuracy against contemporaneous filings/archives, and isolate the subject's direct decisions from co-founders, named C-suite lieutenants (COO/CFO/CTO), and COVID/ZIRP/AI macro tailwinds. Verify historic exits against SEC Form 10-12G / S-1 / Form D filings rather than press recaps.
3. **Pass 3 — Quantitative Operating Record & Peer Benchmarks (`Exhibit E3-A` & `E3-B`)**: Extract hard audited/reported operating metrics tied to exact periods (revenue, net take rate, EBITDA/FCF, SBC, DBNR/NDR, RPO, RAUM/accounts, TSR vs S&P indices, multi-year Form D rounds, regional statutory parent accounts, full M&A ledger). Contrast performance directly in **`Exhibit E3-B`** against 3–5 named sector peers (Archetype A–C) or boutique peer unit economics + parameterized Transferable SDE formula (Archetype D).
4. **Pass 4 — Governance, Board Interlocks & Capital Alignment (`Exhibit E4`)**: Map every public/private board seat, committee chair, non-profit fiduciary role, co-founder equity split, angel/VC portfolio overlap, and angel-to-acquisition history. Check **exact director independence counts**, prior regulatory sanctions against co-directors, exchange/listing conflicts, related-party vendor/lease/co-investment disclosures (`DEF 14A` / `Form ADV Item 10` / `Form 990 Schedule L`), Form 4 XML insider sales vs 10b5-1 adoption dates, and share pledging rules/waivers.
5. **Pass 5 — Adversarial Red-Team & Standalone Negative-Proof Ledger (`Exhibit E5-A` & `E5-B`)**: Run primary regulatory, litigation, corporate-standing, domain-dormancy, and ToS/filing contradiction forensics. Check both federal dockets (`PACER`/`CourtListener`) and public state-court/SOS mirrors (`Trellis`/`UniCourt`, `BizProfile`/`OpenCorporates`) plus `OCC Corporate Decisions`, `State AG` settlements, foreign regulators (`FCA`/`CBI`/`AGCOM TAR Lazio`), `FTC`/`DOJ`/`CFPB`/`OFAC`, and `SBA PPP`. Always trace lawsuits from initial complaint/MTD through **terminal disposition** (stipulated dismissal, judgment, consent decree). Log every searched registry, exact query string, date checked, HTTP status (`0 hits` vs `401/403/429`), and verified outcome in standalone **`Exhibit E5-B`**.
6. **Pass 6 — Reconciliation, Hurdle Framing & Off-List Reference Matrix (`Exhibits E6-Reconcile`, `E7-A`, `E7-B`, `E8`)**: Reconcile cross-source conflicts cleanly (`§7`), build parameterized return/turnout/SDE hurdle sensitivity (`E7-A`), define **`Exhibit E7-B` Updateable Evidence Triggers & Dual-Gate Conditions Precedent**, and design 6–10 strictly **off-list** counterparty reference cohorts (`E8`)—never querying current insiders as impartial references—each with an explicit `Disconfirming Answer ("Kill Signal")`.

## Mandatory Dossier Output Architecture

Follow the exact section order and Markdown exhibit templates in [`references/exhibits-and-tables.md`](references/exhibits-and-tables.md):
- `As of YYYY-MM-DD.` header + Subject/Lens/Archetype block
- `## 1. Investment Committee Decision Summary` + **`Exhibit E1` (Scorecard)**
- `## 2. Archetype Context & Canonical Calibration`
- `## 3. Career Chronology & Counterfactual Attribution` + **`Exhibit E2`**
- `## 4. Operating Outcomes, Capital History & Sector Benchmarks` + **`Exhibit E3-A`** & **`Exhibit E3-B`**
- `## 5. Governance, Network Interlocks & Capital Alignment` + **`Exhibit E4`**
- `## 6. Adversarial Red-Team & Negative-Proof Audit` + **`Exhibit E5-A`** & **`Exhibit E5-B`**
- `## 7. Cross-Source Discrepancy Log` (`Exhibit E6-Reconcile`)
- `## 8. Parameterized Hurdles, Updateable Evidence Triggers & Conditions Precedent` + **`Exhibit E7-A`** & **`Exhibit E7-B`**
- `## 9. Off-List Reference-Check Diligence Matrix` + **`Exhibit E8`** (6–10 off-list cohorts + `Kill Signal`)
