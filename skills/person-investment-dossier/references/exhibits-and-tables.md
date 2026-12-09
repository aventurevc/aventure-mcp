# Mandatory Exhibits & Dynamic Tables Reference

Every institutional People Dossier must emit these structured Markdown exhibits as dynamic research outputs. Replace bracketed notes cleanly; never emit placeholder cells (`TBD`, `...`) or broken Markdown links (`?utm_source=...`). When a metric is unavailable in primary records, write `Not disclosed` or `Not verified` with the searched source.

---

## `## 1. Investment Committee Decision Summary` + Exhibit E1: Diligence Scorecard & Risk Matrix

| Diligence Dimension | Rating | Decisive Evidence Summary (with Source) | Key Diligence Gating Question |
|---|---|---|---|
| **Operating Execution & Scaling** | Strong / Mixed / Watch / Unverified | ... | ... |
| **Tenure Attribution (Counterfactual)** | Strong / Shared / Inflated / Unverified | ... | ... |
| **Governance, Control & Alignment** | Strong / Watch / Adversarial | ... | ... |
| **Network Interlocks & Conflicts** | Strong / Watch / Compromised | ... | ... |
| **Legal, Regulatory & Integrity Record** | Clean / Watch / Adverse | ... | ... |
| **Key-Person & Bench Durability** | Deep / Thin / Fragile | ... | ... |

---

## `## 3.` Exhibit E2: Verified Career Chronology & Counterfactual Tenure Attribution

| Period (`YYYY-MM`) | Organization | Exact Verified Title | Verification Tier | Inherited Baseline -> Exit / Current Outcome | Counterfactual Attribution (Subject vs Co-Founders / Team / Macro) | Primary Source |
|---|---|---|---|---|---|---|

---

## `## 4.` Exhibit E3-A: Operating Outcomes, Capital History & M&A Ledger

Use archetype-appropriate metrics (`TPV`, `Revenue`, `GAAP GM%`, `FCF`, `SBC`, `DBNR`, `RPO`, `RAUM`, `Accounts`, `Form D Raises`, `Regional Parent Filings`, `SBA PPP`). Add a separate M&A / Investment Ledger sub-table whenever the subject executed 2+ material deals or angel-to-M&A transactions.

## `## 4.` Exhibit E3-B: Sector-Peer Operating, TSR & Valuation Benchmark Table (MANDATORY)

Name 3–5 public or directly comparable peers with **exact reporting period/date** alongside the subject's anchor entity:

| Company / Entity | Reporting Period | Scale Metric (Rev / TPV / RAUM) | Growth (YoY%) | Gross / Op / FCF Margin | Valuation Multiple / Fee Model | Key Governance / Compliance Contrast | Primary Source |
|---|---|---|---|---|---|---|---|

*(For Archetype C public companies, add 1-year / 3-year / 5-year Total Shareholder Return (TSR) vs Peer Median, S&P 500, and S&P 500 IT plus Form 4 10b5-1 sales ratio. For Archetype D SMBs without audited peers, show industry boutique consulting benchmark ranges for utilization, gross margin, and billable principal replacement cost paired with an explicit `Target: Not disclosed — VDR required` row.)*

---

## `## 5.` Exhibit E4: Governance, Board Interlocks & Capital Alignment Matrix

Map every board seat, non-profit fiduciary role, co-founder equity split, angel/VC overlap, exchange/listing conflict, co-director regulatory sanction, and related-party contract/lease (`DEF 14A` / `Form ADV Item 10` / `Form 990 Schedule L`):

| Counterparty / Entity | Relationship & Role | Period / Round | Equity / Control / Financial Exposure | Governance, Bandwidth, or Related-Party Conflict Assessment | Primary Source |
|---|---|---|---|---|---|

---

## `## 6.` Exhibit E5-A: Adversarial Governance, Regulatory & Litigation Red-Flag Matrix

Include terminal docket disposition for every lawsuit (`complaint -> MTD -> stipulated dismissal / judgment / fine`):

| Risk Vector & Venue / Docket | Verified Primary Record & Current Procedural Status | Severity / Financial Exposure | Deal-Structure or IC Underwriting Mitigant | Primary Source |
|---|---|---|---|---|

## `## 6.` Exhibit E5-B: Standalone Negative-Proof Ledger (MANDATORY)

Every zero-hit check, excluded namesake, and access-gated endpoint lives here cleanly separated from substantive red flags:

| Registry / Docket / Agency | Exact Query, CIK/CRD/Docket Scope & Homonyms Tested | Date Checked | HTTP / Access Outcome | Verified Negative Result (No Positive Inference Rule) |
|---|---|---|---|---|
| SEC EDGAR EFTS (`Form D / 4 / DEF 14A / 10-K / 10-Q / 10-12G`) | ... | `YYYY-MM-DD` | `HTTP 200` / ... | ... |
| SEC IAPD API & FINRA BrokerCheck API | ... | `YYYY-MM-DD` | `HTTP 200` / ... | ... |
| Federal Courts (`CourtListener` / `PACER`) & Regulators (`OCC`, `FTC`, `DOJ`, `CFPB`, `OFAC`, `FinCEN`) | ... | `YYYY-MM-DD` | ... | ... |
| State Courts (`Trellis` / `UniCourt` / Chancery / Superior) & State AGs | ... | `YYYY-MM-DD` | ... | ... |
| State SOS & Public SOS Mirrors (`BizProfile` / `OpenCorporates`) | ... | `YYYY-MM-DD` | ... | ... |
| Tax / Non-Profit / Domain / Tech (`ProPublica 990 & PPP`, `Verisign RDAP`, `GitHub API`) | ... | `YYYY-MM-DD` | ... | ... |

---

## `## 7.` Exhibit E6-Reconcile: Cross-Source Discrepancy Log

| Subject / Field | Conflicting Claims (Source A vs Source B) | Verified Ground Truth & Methodological Explanation | Governing Source |
|---|---|---|---|

---

## `## 8.` Exhibit E7-A & E7-B: Parameterized Hurdle Math, Evidence Triggers & Conditions Precedent (MANDATORY)

### Exhibit E7-A: Parameterized Hurdle / Sensitivity Table
*(Return-hurdle exit EV matrix for Archetype A; unit/breakeven sensitivity for Archetype B; activist turnout `F / (F + N*t)` & SBC-adjusted FCF sensitivity for Archetype C; `Transferable SDE Bridge` retention vs replacement-comp matrix for Archetype D. Label every assumption transparently as an equation input, never a real-world company projection.)*

### Exhibit E7-B: Updateable Evidence Triggers & Dual-Gate Conditions Precedent

| Gating Hypothesis / Underwriting Risk | Current Assessment | Confirming Proof (Upgrades Verdict / Terms) | Disconfirming Trigger (Walk-Away / Price Cut) | Closing Condition Precedent (Pre-Close / VDR Deliverable) |
|---|---|---|---|---|

*(Separate **Equity Underwriting Conditions** — e.g., audited GAAP net revenue, cohort retention, clean cap table — from **Fiduciary / Control Conditions** — e.g., Form ADV amendment curing exclusivity/marketing defects, IP/PIIA release, asset-purchase liability fence.)*

---

## `## 9.` Exhibit E8: Off-List Reference-Check Diligence Matrix

Quarantine **current insiders** (current CEO, CFO, sitting friendly directors, issuer GC) out of off-list reference rows unless paired explicitly against adversarial/departed external counterparties. Include 6–10 non-generic cohorts:

| # | Off-List Counterparty Cohort (Named Where Public) | Empirical Hypothesis Under Test | Exact Diligence Probe Question | Disconfirming Answer ("Kill Signal") |
|---|---|---|---|---|
