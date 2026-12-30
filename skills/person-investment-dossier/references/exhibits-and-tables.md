# Dossier Exhibits

Use the `company-research-report` report contract (`references/tables-and-visuals.md`) for table and chart format, citations, and missing values. The identifiers below go in the exhibit's id and its reference, not its title. Include a missing value only when it matters to the comparison (`aventure-cookbook` §10 step 11).

## scorecard

Table. Columns: Topic, What the record shows, What remains to be checked, Source. Cover business results, the person's part in them, who controls the company, possible conflicts, documented legal and regulatory matters, and who could take over. Include only rows that bear on the decision. Describe the event or finding rather than rating the person or calling the record clean.

## chronology and milestones

Table `chronology`. Columns: Dates (`YYYY-MM`), Organization, Role, What they inherited, What changed, What they did, Source. Identify self-reported roles where used. Describe the person's actions only where the record establishes them.

Chart exhibit `milestones`: a `TIMELINE` figure of the dated events that changed the subject's position, each entry quoting its source verbatim. A whole dossier file, abbreviated to one section:

````markdown
```report
{
  "subjectType": "PERSON",
  "title": "Jordan Ellis",
  "subtitle": "Chief executive, Northwind Robotics",
  "asOfDate": "2026-12-10",
  "executiveVerdict": "Review Northwind's voting agreement before taking a minority stake. Its published charter describes share classes but does not establish which holders vote together [3].",
  "metric": [
    { "label": "Years as CEO", "value": "7 years", "period": "Since April 2019 [1]" },
    { "label": "Series C valuation", "value": "$1.9B", "note": "September 2022 [2]" }
  ]
}
```

## Key points

- Ellis took over from Northwind's founder [1].
- Two new investors led the Series C [2].
- The charter gives preferred shareholders a separate vote on a sale [3].

## Roles and milestones

### From appointment to Series C
Northwind named Ellis chief executive in April 2019 [1]. The Series C closed in September 2022 [2] ({exhibit:milestones}).

```exhibit
{ "id": "milestones", "title": "The Series C closed 41 months after the leadership change", "subtitle": "April 2019 to September 2022",
  "figure": { "type": "TIMELINE", "title": "Chief executive appointment and Series C",
    "entry": [
      { "label": "2019-04", "cell": [ { "excerpt": "Named chief executive after the founder stepped down", "citation": 1 } ] },
      { "label": "2022-09", "cell": [ { "excerpt": "Closed a Series C led by two new investors", "citation": 2 } ] } ] },
  "source": "Company releases", "asOfDate": "2026-12" }
```

## Sources

[1] Northwind Robotics, leadership announcement - https://example.com/leadership
[2] Northwind Robotics, Series C announcement - https://example.com/series-c
[3] Northwind Robotics, charter - https://example.com/charter
````

## operating-record and peer-benchmark

`operating-record`: a table of archetype-appropriate metrics with period and basis (total payment volume, revenue, gross margin, free cash flow, stock compensation, net revenue retention, remaining performance obligations, assets under management, accounts, Form D raises, regional parent filings, assistance-loan records). Add a second table, `ma-ledger`, when the subject led two or more material deals. Sourced yearly series become `COLUMN` charts.

`peer-benchmark`: name three to five public or directly comparable peers with exact reporting periods beside the subject's company. Columns: Company, Period, Size measure (name the measure), Growth, Margins, Valuation multiple or fees, Who controls the company, Source. Split into `peer-scale` and `peer-valuation` if needed. For a listed company, add 1-, 3-, and 5-year total shareholder return against the peer median and two indexes, and the share of insider sales under a preset trading plan. For a small consultancy, compare billable time, gross margin, and the cost of hiring someone to replace the owner. If the subject's figures are unknown and matter to the purchase, name the records to request. A `BAR` ranks peers on one shared measure.

## governance

Table. Columns: Organization or person, Relationship, Date or round, Ownership or financial interest, Possible conflict, Source. Cover board seats, nonprofit fiduciary roles, co-founder ownership, overlapping investments, exchange or listing conflicts, sanctions against fellow directors, and related-party contracts or leases. For a private founder-CEO, use the rows in `archetype-playbooks.md` §Private-company governance rows.

## Legal and regulatory matters

Use `red-flags` as the exhibit id. Columns: Matter, Court or regulator and case number, Latest dated action, Possible consequence, What would reduce the risk, Source. Follow each case to the latest verified ruling, dismissal, judgment, or settlement. Distinguish allegations from findings and proceedings against the person from those against the company.

## reconciliation

Columns: Fact in dispute, What each source says, Which figure or date to use and why, Source. Show both values when a material date, title, or figure in aVenture differs from the company's own announcement.

## hurdle

Show the calculation and its assumptions as an illustration, not a forecast. For a large private company, use a `MATRIX` of returns by purchase and sale multiple and show how the value changes if minority voting rights are limited. For an early-stage company, show the sales needed to break even and how long cash will last, using disclosed prices and funding only. For a listed company, show how voting power changes if fewer other shareholders vote (`F / (F + N*t)`, with each input defined) and how stock compensation changes free cash flow. For a small business, use a `WATERFALL` from verified seller's discretionary earnings to earnings under a new owner, allowing for a replacement salary, added overhead, and clients who leave. Use a `MATRIX` at 100%, 90%, and 80% client retention.

## triggers

Columns: What matters, What we know, What to verify, What would change the decision, Required before closing. Include financial terms (audited revenue, how many customers stay, and who owns which shares) and control terms (amended registrations, rights to the intellectual property, and which liabilities the buyer takes on) where relevant.

## references

Columns: Who to ask, What they can speak to, Question, What answer would change the decision. Use six to ten specific groups; name them when public. Check current insiders' accounts with people who left or had opposing interests.
