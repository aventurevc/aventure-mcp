# Dynamic Tables, Figures & Automated PDF Payload Contract

Investment-banking deliverables communicate faster through dense, well-structured tables and clean visual exhibits than walls of undifferentiated paragraphs. Generate dynamic tables and typed figures automatically whenever underlying evidence supports >=2 entities, periods, forces, or metrics, and hand off clean structured inputs to generate institutional PDFs.

---

## 1. Mandatory Dynamic Markdown Tables

Never force prose to hold tabular comparisons. Whenever a section compares >=2 entities, rounds, phases, or risk vectors, emit clean Markdown tables (`<= 7` columns max so automated Letter PDF layouts remain uncramped) with aligned units, periods, and inline `[n]` citation indices in every data cell. Cite public web/SEC URLs or `https://aventure.vc/companies/<slug>` in `## Sources`, never raw API endpoint URLs:

1. **Snapshot KPI Strip & Capitalization Summary** (`Metric | Value | Period / As-Of | Scope / Basis | Source`)
2. **Funding & Capital History Table** (`Date | Round / Facility | Amount | Post-Money Val / Terms | Instrument | Lead & Key Investors | Source`) — or Capital Structure & Liquidity table for public companies (`Line Item | FY-2 | FY-1 | LTM / Latest Q | YoY / Note | Source`)
3. **Direct Competitive Benchmarking Matrix** (`Company | Ownership / Stage | Target Buyer & Stack | Pricing / Unit | Scale / Capital | Edge vs. Gap | Source`) — always place Subject in row 1
4. **Porter's Five Forces Structural Scorecard** (`Force | Rating (LOW/MED/HIGH) | 2-Yr Direction | Decisive Structural Driver | Evidence & Source`)
5. **SWOT Cross-Action Decision Matrix** (`Pairing | Specific Strategic Action | Owner / Prerequisite | Trade-Off & Risk | Observable Success Metric`)
6. **Bear-Case Risk & Falsification Register** (`Risk Vector | Mechanism & Failure Path | Exposure Severity | Existing Mitigant vs. Residual | Early-Warning Signal & Reversal Threshold`)
7. **Disclosure Ledger & Data Gaps Table** (`Required Diligence Item | Status (Not Disclosed / Not Found / Conflicting) | Affected Conclusion | Concrete Verification Next Step`)

---

## 2. Typed Visual Figures (`figure` Array for Report Rendering & PDF Charts)

Every report should produce 1–4 structured figures matching the report's core analytical arguments (and compatible directly with the PDF renderer):

- **`COMPARISON` (<=4–6 columns, 2–12 rows):** Best for head-to-head rival trade-offs, pricing/unit cost tiers, or risk-vs-mitigant matrices. Row 1 = subject. Every cell carries an exact quoted or observed value (`<=200` chars) and its citation index.
- **`TIMELINE` (2–12 dated milestones, oldest first):** Best for capital-raising progression, factory/commercial launch cadence, M&A roll-ups, or regulatory approval milestones. Use exact source dates for row labels.
- **`FLOW` (2–12 ordered steps):** Best for buyer purchase/procurement flow, unit-economics conversion funnel (Customer Touch -> Onboarding -> Utilization -> Gross Profit -> Retention), or manufacturing/value chain bottlenecks.
- **`METRIC` (1–12 headline figures):** Best for quantitative proof tiles (Revenue, YoY Growth, EV/Sales, Backlog, Total Raised, Gross Margin, Headcount) with exact units, period, and short `<=80`-char values.

*Strict grounding rule:* Every figure cell must reflect exact source figures without silent rounding conflicts, invented shares, or unverified scores. When a numeric column allows cross-company comparison (e.g., funding raised or valuation), also ensure units match so the PDF generator can plot scaled comparison bars cleanly.

---

## 3. Automated PDF Report Generation (`aventure research report pdf`)

Once your analysis and structured data are ready, automatically generate a clean, institutional multi-page PDF without asking the user to copy-paste Markdown:

### Option A — Directly from aVenture Run / Entity (Fastest when saved run or profile exists)
- After an aVenture deep-analysis run completes: `aventure research runs wait --run-id <run-id> --pdf report.pdf` (or run PDF export directly on saved run/entity JSON).

### Option B — Full Client-Harness Synthesis + aVenture Structured Data (Highest Quality)
Write a JSON payload matching the report generator schema to `report-input.json`, optionally combining live `format="json"` aVenture records (`entity`, `fundraiseRound`, `person`, `peer`) with your client-harness-authored `markdown` (or structured `section`), `archetype`, `executiveVerdict`, `metric`, `force`, `swot`, `figure`, `table`, and `citation`:

```json
{
  "archetype": "LARGE_PRIVATE",
  "title": "CelLink Corporation",
  "subtitle": "Institutional Equity & Credit Diligence Report",
  "website": "https://cellinktechnologies.com",
  "headquarters": "San Carlos, CA, US",
  "foundedYear": 2011,
  "industry": "Automotive Components / Electrification",
  "asOfDate": "2026-12-08",
  "executiveVerdict": "Concise 3-4 sentence thesis, mechanism, binding constraint, and bear-case trigger [1][2].",
  "metric": [
    { "label": "Total Raised", "value": "$500M+", "note": "Equity + DOE loan track", "period": "Cumulative" }
  ],
  "force": [
    { "name": "Rivalry Among Existing Competitors", "intensity": "MEDIUM", "score": 2, "rationale": "Mechanism with citation [1].", "citationIndex": [1] }
  ],
  "swot": {
    "strength": ["Automated high-speed flex-harness manufacturing [1]"],
    "weakness": ["High capex absorption prior to factory utilization [2]"],
    "opportunity": ["800V EV architecture migration reducing copper mass [1]"],
    "threat": ["OEM vertical integration or demand cyclicality [2]"]
  },
  "markdown": "## 1. Corporate Profile & Business Model\n...",
  "citation": [
    { "index": 1, "title": "Primary Source Title", "url": "https://example.com", "quote": "Exact supporting fact", "publishedAt": "2026-01-15" }
  ]
}
```

Then run:
`aventure research report pdf --input report-input.json --out company-report.pdf`

To automatically merge live aVenture capitalization rounds, leadership rosters, and similarity peers alongside your Markdown or JSON file, pass `--entity-slug <slug>` (or `--entity-id <uuid>`).

Always render page thumbnails (`pdftoppm -png -r 140 company-report.pdf page` where available) or verify zero clipping/overflow before concluding. Use plain ASCII hyphens (`-`) inside numeric ranges and dash punctuation to ensure crisp typography across all PDF viewers.
