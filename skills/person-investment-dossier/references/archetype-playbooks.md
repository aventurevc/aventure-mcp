# Archetype Playbooks: Underwriting Lenses & Mandatory Checks

Choose the research checks for the subject's main company or investment vehicle and apply them with [`adversarial-diligence.md`](adversarial-diligence.md). The category names and model labels below are for working notes; `exhibits-and-tables.md` gives the reader-facing form.

## Archetype A — Large Established Private (Late-Stage Growth / Pre-IPO Secondary)
- **Lens**: Pre-IPO secondary block or late-stage primary round; focus on minority voting subordination, liquidity timing, M&A discipline, regulatory licensing, and bench depth.
- **Mandatory Filings & Disclosures**: All multi-year SEC Form D / D/A filings (`amounts, investor counts, dates, signatories`), statutory regional accounts (Irish CRO / UK Companies House / EU subsidiaries reconciled vs consolidated net revenue — never confuse regional revenue with group GAAP), any public-company board `DEF 14A` & `Form 4` XMLs held by the executive, early-exit SEC `Form 10-12G`/`S-1` filings, plus OCC / FTC / CFPB / State AG / FinCEN banking & BaaS compliance actions.
- **Mandatory Operating & Conflict Checks**: Multi-year TPV/ARR trajectory, headcount/layoff discipline, implied EV/Net-Rev vs **3–5 public comps** (listed companies that share the subject's business model), full M&A ledger including recent AI/infrastructure deals, C-suite & independent-director turnover rate, related-party vendor/co-investment/board-incubation ties (directors' funds or AI startups tied to the issuer), and SEC/enforcement histories on sitting directors.
- **Parameter model (`hurdle` exhibit)**: Implied entry multiple vs public peer median EBITDA/FCF conversion & IPO/tender discount scenarios; minority governance haircut table.

## Archetype B — Brand-New Emerging Private (Pre-Seed / Seed / Early Series A)
- **Lens**: Founder-market fit, claim-inflation vs verified execution, technical ship proof, early regulatory readiness, and co-founder deadlock/equity hygiene.
- **Mandatory Filings & Disclosures**: Full SEC Form ADV `Part 1A`, `Part 2A`, `Part 2B`, and `Form CRS` via SEC IAPD API/PDF (if fintech/adviser), SEC EDGAR Form D (`0` filings check for SAFE/Reg D), FINRA BrokerCheck API, state SOS entity formation (`Delaware` / operating state), `GitHub` org/repo commit verification, university honors / student-fund investor letters, and launch distribution telemetry.
- **Mandatory Operating & Conflict Checks**: Cross-check every signed regulatory answer (`Item 1.I/L`, `Item 2.A.(11)` Rule 203A-2(e) exclusivity, `Item 2.C` state notice filings, `Item 5` RAUM/accounts/custodians/marketing, `Item 6` outside business, `Item 8` discretion/asset scope, `Item 10` vendor conflicts, `Item 12.A` balance-sheet assets) against live web pages, Terms of Use (`STOP` / revocation clauses vs trading authority), Privacy Policy (`Reg S-P` updates), and phone/chat modals. Compare against **3–5 sector peers** (direct peers in the subject's own vertical). Contrast pre-launch internships (`2-mo Summer Analyst`, post-departure scale) cleanly in counterfactual attribution.
- **Parameter model (`hurdle` exhibit)**: Explicit unit/runway breakeven & customer-retention sensitivities using disclosed pricing/capitalization only (zero fabricated ARR).

## Archetype C — Established Public (NYSE / NASDAQ Executive)
- **Lens**: Public equity long/short stewardship, dual-class sunset dynamics, capital-allocation durability, activist vulnerability, and insider alignment.
- **Mandatory Filings & Disclosures**: **Latest Form 10-Q** + latest **Form 10-K** + **DEF 14A Proxy** + **all Form 8-Ks (YTD)** + **complete Form 4 XML audit** (`count, shares sold, USD proceeds, monthly cadence, exact Rule 10b5-1 adoption dates, % discretionary vs programmatic, super-votes extinguished, share pledging waivers`) + local/state/foreign judicial dockets (`Chancery`, federal, `TAR Lazio` / foreign copyright / IP / employment suits).
- **Mandatory Operating & Conflict Checks**: Multi-year financial & SaaS KPI matrix (Revenue, YoY%, GAAP GM%, GAAP/Non-GAAP Op Margin, SBC, OCF, CapEx, FCF, DBNR/NDR, RPO, >$100K customers, `$ convertibles`, co-lo/capex commitments) plus **3–5 named sector peers** (e.g., Fastly, Akamai, Zscaler, CrowdStrike, Datadog) and **1/3/5-yr TSR vs S&P 500, S&P 500 IT, and peer median**. Audit **all** directors (`X of Y` independent strictly matching NYSE/NASDAQ rules), exchange/IPO/board interlocks, related-party aircraft/family/venue transactions, angel-to-M&A self-dealing, founder voting power **as of the latest 10-Q** (watching 50% sunset transitions!), and full C-suite turnover.
- **Parameter model (`hurdle` exhibit)**: Activist non-founder voting turnout formula (`founders / (founders + non_founders * t)`) and `0%/50%/100%` SBC-adjusted FCF valuation sensitivity.

## Archetype D — Tiny / Micro SMB (LMM Search-Fund / Tuck-In Acquisition)
- **Lens**: Standalone search-fund LBO vs consulting tuck-in viability, transferable earnings vs personal practitioner goodwill, entity good-standing, and successor liabilities.
- **Mandatory Filings & Disclosures**: Exact state Secretary of State corporate ID, officers/directors/agent, standing & FTB/tax delinquency (use public SOS mirrors `BizProfile`/`OpenCorporates` whenever direct SOS returns `429`), business tax certificates (e.g., city BTRC), **SBA PPP loan registry** (check entity type consistency & owner-comp math vs concurrent employment), **ProPublica IRS Form 990** on any non-profit boards (check `Schedule L` conflict flags & officer titles), Verisign RDAP + Wayback + live site DOM/metadata/email-typo dormancy audit, related-entity address overlaps (`EIN`/`SOS`), SEC EDGAR Form D XMLs for any private-company advisory/angel claims, and state Superior Court / federal docket mirrors (`Trellis`/`UniCourt`).
- **Mandatory Operating & Conflict Checks**: Separate prior W-2 employer scale (each named prior employer) and former-employer repeat consulting from independent third-party contracts; verify active outside employment / PIIA IP ownership & moonlighting risk; map homonyms rigorously; never use scraped B2B headcount (`neuron.com`) or directory estimates as proven revenue/payroll; frame **Asset Purchase Only**, heavy contingent earnout (`60%–80%`), and California `Bus. & Prof. Code § 16601` goodwill-sale non-compete mechanics. Compare against boutique consultancy peer economics (utilization, revenue/billable head, replacement principal compensation).
- **Parameter model (`hurdle` exhibit)**: Explicitly parameterized **Transferable SDE Bridge** (`Verified SDE - Replacement Comp - Incremental Overhead - Client Attrition`) over `100%/90%/80%` retention scenarios without inventing unverified baseline revenue.

## Private-company governance rows

Use these topics in `governance` for a private founder-CEO. The middle column guides research. Use the last column only when the missing fact would change the decision or is needed before closing.

| Topic for the report | Evidence to read first | What to ask the company for |
|---|---|---|
| Who owns the company | Form D officer and director lists, round announcements, charter filings | Ownership by holder and share class, counting options and shares that could convert |
| Voting rights | State charter filing, any published certificate of incorporation | Charter, matters that require separate approval, and votes per share for each class |
| Who has agreed to vote together | Company statements, filings that attach the agreement | Voting agreement and any irrevocable proxy, with the holders bound |
| Which shareholders can sell | Company announcements, news, round documents | Tender price, who could sell, sale limits, and what the subject sold |
| Who sits on the board | Company site, round announcements, Form D | Directors by seat type (common, preferred, independent), observers, and committees |
| Business with owners or directors | Registry and property records, announcements | Leases, vendors, aircraft, and shared investments that involve owners or directors |
| Who could take over | Leadership records, announcements | Succession plan and key-person insurance coverage |

Distinguish company statements from filings at each finding. When an unresolved fact is material, put the request in `triggers`; it is a closing condition only when the decision actually depends on it.
