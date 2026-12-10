# Dossier Exhibits

Each exhibit below is a titled table or a chart exhibit in the report contract (`company-research-report` skill, `references/tables-and-visuals.md`): a bold finding-sentence line above a Markdown table with a `Source:` line below, or a fenced `exhibit` block. Give each an id so the text can cite `{exhibit:<id>}`. A table holds at most eight columns; when an exhibit needs more, split it into two exhibits that each make one point. Write `Not disclosed` or `Not verified` with the searched source in any cell without a primary record; never leave a placeholder.

## scorecard

Table. Columns: Dimension, Rating, Decisive evidence, Gating question. Rows: operating execution and scaling (Strong, Mixed, Watch, Unverified); tenure attribution (Strong, Shared, Inflated, Unverified); governance, control, and alignment (Strong, Watch, Adversarial); network interlocks and conflicts (Strong, Watch, Compromised); legal, regulatory, and integrity record (Clean, Watch, Adverse); key-person and bench depth (Deep, Thin, Fragile).

## chronology and milestones

Table `chronology`. Columns: Period (`YYYY-MM`), Organization, Verified title, Verification tier, Inherited baseline to exit or current outcome, Attribution (subject, co-founders, team, macro), Source. Seven columns.

Chart exhibit `milestones`: a `TIMELINE` figure of the dated events that changed the subject's position, each entry quoting its source verbatim. A whole dossier file, abbreviated to one section:

````markdown
```report
{
  "subjectType": "PERSON",
  "title": "Jordan Ellis",
  "subtitle": "Founder and chief executive, Northwind Robotics",
  "asOfDate": "2026-12-10",
  "executiveVerdict": "Ellis built Northwind from a pilot to a $1.9B valuation, but control terms are undisclosed and bind any minority position [1][2].",
  "metric": [
    { "label": "Tenure as CEO", "value": "7 years", "period": "2019-04 to date" },
    { "label": "Capital raised under tenure", "value": "$412M", "note": "5 rounds" },
    { "label": "Board seats held", "value": "3", "note": "2 private, 1 listed" }
  ]
}
```

## Key points

- The chief executive role began in 2019-04 after the founder stepped down [1].
- The Series C closed 41 months later with two new lead investors [2].
- Voting rights and tender terms are not public; the dossier lists the request [3].

## Career chronology

### Leadership change to Series C
Ellis was named chief executive in 2019-04 [1] and the Series C closed in 2022-09 [2] ({exhibit:milestones}).

```exhibit
{ "id": "milestones", "title": "The Series C closed 41 months after the leadership change", "subtitle": "Dated milestones, 2019 to 2022",
  "figure": { "type": "TIMELINE", "title": "Dated milestones",
    "entry": [
      { "label": "2019-04", "cell": [ { "excerpt": "Named chief executive after the founder stepped down", "citation": 1 } ] },
      { "label": "2022-09", "cell": [ { "excerpt": "Closed a Series C led by two new investors", "citation": 2 } ] } ] },
  "source": "Company releases", "asOfDate": "2026-12" }
```

## Sources

[1] Northwind Robotics, leadership announcement - https://example.com/leadership
[2] Northwind Robotics, Series C announcement - https://example.com/series-c
[3] Company disclosure request log - https://example.com/requests
````

## operating-record and peer-benchmark

`operating-record`: a table of archetype-appropriate metrics with period and basis (total payment volume, revenue, gross margin, free cash flow, stock compensation, net revenue retention, remaining performance obligations, assets under management, accounts, Form D raises, regional parent filings, assistance-loan records). Add a second table, `ma-ledger`, when the subject led two or more material deals. Sourced yearly series become `COLUMN` charts.

`peer-benchmark`: name three to five public or directly comparable peers with exact reporting periods beside the subject's anchor company. Columns: Company, Period, Scale, Growth, Margins, Valuation multiple or fee model, Governance contrast, Source (eight). When more columns are needed, split into `peer-scale` (Company, Period, Scale, Growth, Margins, Source) and `peer-valuation` (Company, Period, Valuation, Governance contrast, Source). For archetype C add 1, 3, and 5 year total shareholder return against the peer median and two indexes, and the share of insider sales made under a pre-set trading plan. For archetype D show boutique-consultancy ranges for utilization, gross margin, and replacement principal cost, with a row `Target: Not disclosed, data room required`. A `BAR` ranks peers on one shared measure.

## governance

Table. Columns: Counterparty or entity, Relationship and role, Period or round, Equity, control, or financial exposure, Conflict assessment, Source. Rows cover every board seat, non-profit fiduciary role, co-founder equity split, investment overlap, exchange or listing conflict, co-director sanction, and related-party contract or lease. For a founder-CEO of a private company use the rows in `archetype-playbooks.md` §Private-company governance rows.

## red-flags and negative-proof

`red-flags`: Risk and venue or docket, Verified record and procedural status, Severity or exposure, Underwriting mitigant, Source. Trace each lawsuit from complaint through terminal disposition (dismissal, judgment, consent decree).

`negative-proof`: every zero-hit check, excluded namesake, and access-limited registry lives here and nowhere else. Columns: Registry, Exact query and identifiers, Date checked, Outcome (hits, zero hits, or the access error returned), Reading. A zero-hit or access-limited row is not a clean record, and the Reading column says so. Row groups: SEC EDGAR (Form D, 4, DEF 14A, 10-K, 10-Q); adviser and broker registries; federal courts and regulators; state courts and attorneys general; state corporate registries and their public mirrors; tax, non-profit, domain, and code registries.

## reconciliation

Subject or field, Conflicting claims (source A and source B), Resolved value and why, Governing source. Include aVenture rows that disagree with the company's own announcement (a valuation, a date, a title) with both values shown.

## hurdle

Parameterized sensitivity, labeled as an equation and never as a projection. Archetype A: a `MATRIX` of return by entry and exit multiple (contract example), plus a minority-governance haircut table. Archetype B: breakeven by unit and runway, from disclosed pricing and capital only. Archetype C: turnout `F / (F + N*t)` for non-founder votes and a sensitivity of free cash flow after stock compensation. Archetype D: a `WATERFALL` from verified seller's discretionary earnings through replacement compensation, incremental overhead, and client attrition to transferable earnings, with a `MATRIX` over 100, 90, and 80 percent retention.

## triggers

Hypothesis, Current assessment, Confirming proof, Disconfirming trigger, Closing condition. Group the rows into equity conditions (audited revenue, cohort retention, a clean cap table) and control conditions (amended registrations, IP release, liability fence).

## references

Number, Cohort (named where public), Hypothesis under test, Probe question, Disconfirming answer (kill signal). Six to ten non-generic cohorts; quarantine current insiders unless paired with departed or adverse counterparties.
