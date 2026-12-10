# Archetype Playbooks: Underwriting Lenses & Mandatory Checks

Classify every subject into **one** primary focal archetype based on their anchor operating company or investment vehicle, then execute every mandatory check below alongside [`adversarial-diligence.md`](adversarial-diligence.md).

## Archetype A — Large Established Private (Late-Stage Growth / Pre-IPO Secondary)
- **Lens**: Pre-IPO secondary block or late-stage primary round; focus on minority voting subordination, liquidity timing, M&A discipline, regulatory licensing, and bench depth.
- **Mandatory Filings & Disclosures**: All multi-year SEC Form D / D/A filings (`amounts, investor counts, dates, signatories`), statutory regional accounts (Irish CRO / UK Companies House / EU subsidiaries reconciled vs consolidated net revenue — never confuse regional revenue with group GAAP), any public-company board `DEF 14A` & `Form 4` XMLs held by the executive, early-exit SEC `Form 10-12G`/`S-1` filings, plus OCC / FTC / CFPB / State AG / FinCEN banking & BaaS compliance actions.
- **Mandatory Operating & Conflict Checks**: Multi-year TPV/ARR trajectory, headcount/layoff discipline, implied EV/Net-Rev vs **3–5 public comps** (e.g., Adyen, PayPal, Block, Toast, Shift4), full M&A ledger including recent AI/infrastructure deals, C-suite & independent-director turnover rate, related-party vendor/co-investment/board-incubation ties (directors' funds or AI startups tied to the issuer), and SEC/enforcement histories on sitting directors.
- **Parameter model (`hurdle` exhibit)**: Implied entry multiple vs public peer median EBITDA/FCF conversion & IPO/tender discount scenarios; minority governance haircut table.

## Archetype B — Brand-New Emerging Private (Pre-Seed / Seed / Early Series A)
- **Lens**: Founder-market fit, claim-inflation vs verified execution, technical ship proof, early regulatory readiness, and co-founder deadlock/equity hygiene.
- **Mandatory Filings & Disclosures**: Full SEC Form ADV `Part 1A`, `Part 2A`, `Part 2B`, and `Form CRS` via SEC IAPD API/PDF (if fintech/adviser), SEC EDGAR Form D (`0` filings check for SAFE/Reg D), FINRA BrokerCheck API, state SOS entity formation (`Delaware` / operating state), `GitHub` org/repo commit verification, university honors / student-fund investor letters, and launch distribution telemetry.
- **Mandatory Operating & Conflict Checks**: Cross-check every signed regulatory answer (`Item 1.I/L`, `Item 2.A.(11)` Rule 203A-2(e) exclusivity, `Item 2.C` state notice filings, `Item 5` RAUM/accounts/custodians/marketing, `Item 6` outside business, `Item 8` discretion/asset scope, `Item 10` vendor conflicts, `Item 12.A` balance-sheet assets) against live web pages, Terms of Use (`STOP` / revocation clauses vs trading authority), Privacy Policy (`Reg S-P` updates), and phone/chat modals. Compare against **3–5 sector peers** (e.g., Wealthfront, Betterment, Composer, Public, Double, Magnifi for retail wealth; or direct vertical SaaS/infra peers). Contrast pre-launch internships (`2-mo Summer Analyst`, post-departure scale) cleanly in counterfactual attribution.
- **Parameter model (`hurdle` exhibit)**: Explicit unit/runway breakeven & customer-retention sensitivities using disclosed pricing/capitalization only (zero fabricated ARR).

## Archetype C — Established Public (NYSE / NASDAQ Executive)
- **Lens**: Public equity long/short stewardship, dual-class sunset dynamics, capital-allocation durability, activist vulnerability, and insider alignment.
- **Mandatory Filings & Disclosures**: **Latest Form 10-Q** + latest **Form 10-K** + **DEF 14A Proxy** + **all Form 8-Ks (YTD)** + **complete Form 4 XML audit** (`count, shares sold, USD proceeds, monthly cadence, exact Rule 10b5-1 adoption dates, % discretionary vs programmatic, super-votes extinguished, share pledging waivers`) + local/state/foreign judicial dockets (`Chancery`, federal, `TAR Lazio` / foreign copyright / IP / employment suits).
- **Mandatory Operating & Conflict Checks**: Multi-year financial & SaaS KPI matrix (Revenue, YoY%, GAAP GM%, GAAP/Non-GAAP Op Margin, SBC, OCF, CapEx, FCF, DBNR/NDR, RPO, >$100K customers, `$ convertibles`, co-lo/capex commitments) plus **3–5 named sector peers** (e.g., Fastly, Akamai, Zscaler, CrowdStrike, Datadog) and **1/3/5-yr TSR vs S&P 500, S&P 500 IT, and peer median**. Audit **all** directors (`X of Y` independent strictly matching NYSE/NASDAQ rules), exchange/IPO/board interlocks, related-party aircraft/family/venue transactions, angel-to-M&A self-dealing, founder voting power **as of the latest 10-Q** (watching 50% sunset transitions!), and full C-suite turnover.
- **Parameter model (`hurdle` exhibit)**: Activist non-founder voting turnout formula (`founders / (founders + non_founders * t)`) and `0%/50%/100%` SBC-adjusted FCF valuation sensitivity.

## Archetype D — Tiny / Micro SMB (LMM Search-Fund / Tuck-In Acquisition)
- **Lens**: Standalone search-fund LBO vs consulting tuck-in viability, transferable earnings vs personal practitioner goodwill, entity good-standing, and successor liabilities.
- **Mandatory Filings & Disclosures**: Exact state Secretary of State corporate ID, officers/directors/agent, standing & FTB/tax delinquency (use public SOS mirrors `BizProfile`/`OpenCorporates` whenever direct SOS returns `429`), business tax certificates (e.g., city BTRC), **SBA PPP loan registry** (check entity type consistency & owner-comp math vs concurrent employment), **ProPublica IRS Form 990** on any non-profit boards (check `Schedule L` conflict flags & officer titles), Verisign RDAP + Wayback + live site DOM/metadata/email-typo dormancy audit, related-entity address overlaps (`EIN`/`SOS`), SEC EDGAR Form D XMLs for any private-company advisory/angel claims, and state Superior Court / federal docket mirrors (`Trellis`/`UniCourt`).
- **Mandatory Operating & Conflict Checks**: Separate prior W-2 employer scale (`Regency`, `Disney`, `Citibank`, `KloudGin`) and former-employer repeat consulting from independent third-party contracts; verify active outside employment / PIIA IP ownership & moonlighting risk; map homonyms rigorously; never use scraped B2B headcount (`neuron.com`) or directory estimates as proven revenue/payroll; frame **Asset Purchase Only**, heavy contingent earnout (`60%–80%`), and California `Bus. & Prof. Code § 16601` goodwill-sale non-compete mechanics. Compare against boutique consultancy peer economics (utilization, revenue/billable head, replacement principal compensation).
- **Parameter model (`hurdle` exhibit)**: Explicitly parameterized **Transferable SDE Bridge** (`Verified SDE - Replacement Comp - Incremental Overhead - Client Attrition`) over `100%/90%/80%` retention scenarios without inventing unverified baseline revenue.

## Private-company governance rows

Use these rows in the `governance` exhibit for a founder-CEO of a private company (archetypes A and B). Public-executive records (proxy statements, insider-trade filings, dual-class sunsets) are usually absent, so each row names where its evidence comes from and what to request when it is undisclosed.

| Row | Evidence to read first | Request from the company when undisclosed |
|---|---|---|
| Cap table and founder ownership | Form D officer and director lists, round announcements, charter filings | Current fully diluted cap table by class and holder |
| Charter and voting rights | State charter filing, any published certificate of incorporation | Charter, protective provisions, and each class's votes per share |
| Voting agreement and proxies | Company statements, filings that attach the agreement | Voting agreement and any irrevocable proxy, with the holders bound |
| Tender and secondary eligibility | Company announcements, news, round documents | Tender terms: price, eligible holders, caps, the subject's own sales |
| Board composition | Company site, round announcements, Form D | Board roster by seat type (common, preferred, independent), observers, committees |
| Related-party dealings | Registry and property records, announcements | Related-party schedule: leases, vendors, aircraft, co-investments |
| Succession and key-person cover | Leadership records, announcements | Succession plan and key-person insurance |

State in the exhibit which rows rest on a company statement and which on a filing. A row with neither is `Not disclosed`, and its request goes to the `triggers` exhibit as a closing condition.
