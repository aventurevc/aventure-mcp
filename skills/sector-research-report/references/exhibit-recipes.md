# Sector Exhibit Recipes

Each recipe says which saved read it comes from, how to compute it, and the exhibit form from the report contract (`company-research-report` skill, `references/tables-and-visuals.md`). Compute from the cleaned rows: the funding-row rules in `company-research-report`, `references/data-quality-and-evidence.md`, run first, and the exclusion table lists every dropped row.

## Capital by year

- **From:** the `fundraiseRound` arrays in the saved search files, replaced by the complete `entities fundraise-rounds list` read for every company whose array holds 20 rounds, the most a search returns.
- **Compute:** keep equity rows only; take the year from the announcement date; convert to one currency; sum by year. Write a second exhibit for rounds per year, because two measures need two exhibits. State disclosed-amount counts: a round without an amount counts in rounds, not in dollars.
- **Note:** "Computed from 25 aVenture company records read 2026-12-10; 4 rows excluded (see exclusion table); coverage 61% of the publisher's tally."

```exhibit
{ "id": "capital-by-year", "title": "Capital raised doubled in 2025 and doubled again in 2026", "subtitle": "Equity raised per year by companies in the set, USD",
  "chart": { "type": "COLUMN", "valueFormat": "CURRENCY",
    "series": [ { "name": "Raised", "point": [ { "label": "2023", "value": 420000000 }, { "label": "2024", "value": 510000000 }, { "label": "2025", "value": 1100000000 }, { "label": "2026", "value": 2300000000 } ] } ] },
  "source": "aVenture funding records for the 25 companies in the set", "asOfDate": "2026-12",
  "note": "Computed from the company records; the 2026 value covers rounds announced through 2026-12-10. Four non-equity rows are excluded." }
```

## Stage mix

- **Compute:** group the same rows by stage label into at most four parts plus Other (for example Seed and earlier, Series A, Series B, Series C and later, Other for unlabeled rounds). Use the window's dollars, and name the window.

```exhibit
{ "id": "stage-mix", "title": "Series C and later rounds hold nearly two thirds of 2025 to 2026 capital", "subtitle": "Equity raised by stage, 2025 to 2026, USD",
  "chart": { "type": "SEGMENT", "valueFormat": "CURRENCY",
    "series": [ { "name": "Raised", "point": [ { "label": "Seed and earlier", "value": 150000000 }, { "label": "Series A", "value": 420000000 }, { "label": "Series B", "value": 640000000 }, { "label": "Series C and later", "value": 2200000000 } ] } ] },
  "source": "aVenture funding records for the 25 companies in the set", "asOfDate": "2026-12",
  "note": "Computed from the company records; rounds without a stage label are excluded and counted in the exclusion table." }
```

## Who leads

- **From:** each record's total raised, recomputed from retained rows (a stored total is a lead only).
- **Compute:** rank companies by recomputed total, largest first, up to 20; the rest go in the table. Name the largest or the subject-of-interest in `emphasis`.

```exhibit
{ "id": "total-raised-ranking", "title": "Company A has raised nearly twice as much as any other company in the set", "subtitle": "Total equity raised to date, USD, top five of 25 companies",
  "chart": { "type": "BAR", "valueFormat": "CURRENCY", "emphasis": ["Company A"],
    "series": [ { "name": "Total raised", "point": [ { "label": "Company A", "value": 1800000000 }, { "label": "Company B", "value": 950000000 }, { "label": "Company C", "value": 640000000 }, { "label": "Company D", "value": 310000000 }, { "label": "Company E", "value": 270000000 } ] } ] },
  "source": "aVenture funding records, recomputed from retained rows", "asOfDate": "2026-12",
  "note": "Stored totals differ for two companies; see the exclusion table." }
```

## Comparable table

A titled table with at most eight columns: Company, Headquarters, Founded, Total raised, Latest round (date and amount), Valuation (basis and date), Headcount (date), Source. A cell with no record reads `n/d`. Companies outside aVenture appear with their source and the label "outside aVenture".

## Investor map

- **From:** the complete company-wide `entities fundraise-investor-joins list` read per company, paged with no `--round`, joined to the kept rounds by round id.
- **Compute:** merge only sourced name variants; count companies backed and rounds led in the window per investor; list the top ten. State how many of the set's companies were read, since investors for unread companies are missing.
- Columns: Investor, Type, Companies backed, Rounds led, Window, Source.

## Boundary table

Columns: Company or category, Status (in, out, adjacent), Reason, Source. Include every probed name that was found, not found, or screened out, so a reader can rebuild the set.
