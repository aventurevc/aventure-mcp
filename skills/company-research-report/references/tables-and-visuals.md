# Report File, Exhibits, and Charts

A research report is one Markdown file. The renderer turns it into a paged PDF: a first page with the verdict, headline figures, and key points; sections whose side headings sit in the margin; numbered exhibits (charts and tables) printed where the text discusses them; and a numbered source list. This file is the contract for that Markdown: write to it exactly, check the file before rendering, and look at the pages afterward.

## 1. File layout

````markdown
```report
{
  "subjectType": "COMPANY",
  "title": "Northwind Robotics",
  "subtitle": "Warehouse automation, Austin, Texas",
  "asOfDate": "2026-12-10",
  "executiveVerdict": "Northwind converts pilots to fleet orders faster than its two funded rivals, but 61% of revenue comes from one retailer [1][2].",
  "metric": [
    { "label": "Total raised", "value": "$412M", "note": "5 rounds" },
    { "label": "Last valuation", "value": "$1.9B", "period": "Series C, 2026-03" },
    { "label": "Revenue", "value": "$88M", "period": "FY2025, company-stated" }
  ]
}
```

## Key points

- Fleet orders tripled in 2025 while the installed base doubled [1].
- One customer supplies 61% of revenue; its contract renews in 2027 [2].
- Cash covers 26 months at the 2025 burn rate [3].

## Business and customers

### Who pays and for what
Paragraph text with citations [1]. The funding record shows the step-up ({exhibit:funding-by-year}).

```exhibit
{ "id": "funding-by-year", "title": "Funding tripled between 2023 and 2025", "subtitle": "Equity raised per year, USD",
  "chart": { "type": "COLUMN", "valueFormat": "CURRENCY",
    "series": [ { "name": "Raised", "point": [ { "label": "2023", "value": 60000000 }, { "label": "2024", "value": 110000000 }, { "label": "2025", "value": 190000000 } ] } ] },
  "source": "aVenture funding records", "citationIndex": [3], "asOfDate": "2026-12" }
```

## Sources

[1] Northwind Robotics, 2025 annual letter - https://example.com/letter
[2] Customer contract summary - https://example.com/contract
[3] aVenture company profile - https://aventure.vc/companies/northwind-robotics
````

Rules the renderer applies:

- **Report block.** The fenced `report` block is JSON and comes first. Fields: `subjectType` (`COMPANY`, `PERSON`, `SECTOR`), `title` (the subject's name only), `subtitle`, `asOfDate` (`YYYY-MM-DD`), `executiveVerdict` (one or two sentences: the conclusion and its main condition), `metric` (the headline figures), `archetype`, `headquarters`, `foundedYear`, `industry`, `website`, `ticker`, `operatingStatus`, `preparedBy`, `entityExhibits` (default `true`; set `false` to omit stored funding, leadership, peer, and fact record exhibits), `keyPoint`, `exhibit`, `citation`. Unknown keys are rejected with the list of allowed keys.
- **Headline figures.** The first page prints up to four `metric` entries in equal slots, so give the four that size the subject. `value` is a number with its unit in 12 characters or fewer (`$412M`, `26 months`, `61%`); `label` names it; `note` and `period` state its basis ("FY2025, company-stated"). Words belong in the label or note, never in the value.
- **Key facts.** `headquarters`, `foundedYear`, `industry`, `website`, `ticker`, and `operatingStatus` print as a short list on the first page when at least four are given. With fewer, put them in `subtitle`.
- **Key points.** A `## Key points` section holding one list prints on the first page, not in the body. Give three to five findings, one sentence each, each with its citation and each adding evidence the verdict does not already state.
- **Sections.** Each `##` heading starts a section. Do not number section titles; the page does not need it.
- **Side headings.** A `###` heading directly above a paragraph or list prints in the margin beside it. So does a bold run-in opening such as `**Customer concentration.** One retailer ...`. A side heading names the paragraph's point in 70 characters or fewer; give one to every one to three paragraphs so a reader can skim the margin and get the argument.
- **Paragraphs.** Keep each under 1,100 characters; a paragraph prints whole on one page. Every figure carries a citation `[n]` or a basis tag: `[Observed]`, `[Derived]`, `[Estimate]`, `[Not Disclosed]`, `[Analytical Inference]`. Any other bracketed note prints as typed, so write a calculation in the sentence ("$2.2 billion over 7,000 employees is about $314,000 per employee") and cite its inputs.
- **Reader's words.** Prose rules: `aventure-cookbook` §10 Write the Report. State what is known and what is not ("nine funding rounds are on record", "not disclosed", "read only in summary"). The body never describes how the research was run: no rows, records returned, hits, probes, searches, or "this run". Put method in one short paragraph of the gaps section. A basis tag follows a complete clause and never replaces or repeats it ("Dilution per round is not disclosed.", not "is [Not Disclosed]").
- **Citations.** Write `[n]` after the claim. Adjacent numbers print as one reference after the sentence's punctuation, so `... one retailer [1][2].` prints "... one retailer." followed by a small "[1, 2]".
- **Sources.** A final `## Sources` section with one line per source: `[n] Title - URL` or `[n] [Title](URL)`, optionally followed by a short note (the date read, or `summary only` when the page itself was not read). Cite public pages (`https://aventure.vc/companies/<slug>`, filings, primary pages), never API endpoint URLs.
- **Dashes.** Typographic dashes print as plain hyphens.

## 2. Exhibits

Every chart and every titled table is an exhibit. The renderer numbers exhibits in reading order and prints, for each: `Exhibit N`, the title, the subtitle, the plot or table, then `Source: ... As of ...`.

| Field | Rule |
|---|---|
| `title` | For a chart, the finding it proves, as a sentence without a final period: "Funding tripled between 2023 and 2025", never "Funding history". A table that makes a point takes its finding the same way; a reference table (a roster, a list of checks) takes a plain name: "Companies in the set" |
| `subtitle` | What is measured: measure, unit, period, scope ("Equity raised per year, USD"). Never a list of the table's own column headers |
| `chart`, `table`, or `figure` | Exactly one. A `table` is `{ "header": ["Company", "Raised"], "row": [["Northwind", "$412M"], ["Rival A", "$95M"]] }` (strings) |
| `source` | Where the values come from, in words; add `citationIndex` with the source numbers |
| `asOfDate` | `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`; required for charts. For a quarter or half year give its last month. It prints when it differs from the report's own date |
| `note` | Method or caveat: what was excluded, how a value was derived. Up to 400 characters (title 160, subtitle 200, source 300) |
| `id` | Lower-case words joined by hyphens; lets text cite the exhibit as `{exhibit:<id>}`, which prints "Exhibit N" |

Three ways to place one:

1. **Fenced block** (default). Write a fenced `exhibit` block of JSON where the exhibit belongs, directly after the paragraph that discusses it.
2. **Titled table.** A bold line directly above a Markdown table titles it; `{#id}` after the title gives it an id that text can cite; a `Source:` line directly below becomes its source:

   ```markdown
   **Northwind leads its funded rivals on fleet orders per pilot** {#fleet-conversion}

   | Company | Pilots | Fleet orders | Conversion |
   |---|---:|---:|---:|
   | Northwind Robotics | 31 | 19 | 61% |
   | Rival A | 44 | 12 | 27% |

   Source: company disclosures [1][4].
   ```

3. **Root exhibit.** In JSON input, an entry of the root `exhibit` array prints after the first paragraph that cites it as `{exhibit:<id>}`.

A table without a title line prints as a plain table. A row whose first cell starts with `Total` prints as a total row; total only figures that add up (never valuations or headcounts from different dates). Keep tables to eight columns or fewer, with one unit per numeric column named in its header ("Raised, USD m") and one decimal count per column; put basis and dates in their own column or the note. Write a missing value as `n/d`, `Not disclosed`, or `Not stored`; it prints muted so the figures stay easy to scan.

## 3. Choosing a chart

Pick the form from the question the exhibit answers. One exhibit makes one point.

| Question | `type` | Shape of `series` |
|---|---|---|
| How did a value change over periods? (up to 24) | `COLUMN` | one series; two to four series draw side by side, and `stacked: true` stacks them as parts of each period's total; a period with no value keeps its slot as `"value": null`, and every series lists the same periods in the same order |
| How did one to four series move over time, or across orders of magnitude? | `LINE` | ISO date labels (`2024`, `2024-06`, `2024-06-30`) plot on a time axis, where each series keeps its own dates; labels that are not dates must match across series, in order; `scale: "LOG"` for values that span 10x or more; each series needs two or more points, and each observation is marked |
| How do subjects rank on one measure? (up to 20) | `BAR` | one series, largest first; `emphasis` names the bars the title counts |
| How do two measures relate across subjects? | `SCATTER` | each point has `x` and `value`; set `xLabel` and `valueLabel`; every point is labeled up to 12 points, beyond that only those named in `emphasis` |
| How does one total become another? (add-backs, sources and uses, a revenue bridge) | `WATERFALL` | one series; first and last points have `total: true`, the others are signed changes |
| What range does each method or scenario give? (valuation ranges) | `RANGE` | each point has `low` and `high`, optional `value` for the central case; `marker` draws a reference such as the asking price |
| How does one whole divide? (up to four parts plus Other) | `SEGMENT` | one series per whole; points are the parts |
| How does an output vary with two inputs? (return by entry and exit multiple) | `MATRIX` | one series per row (up to 12); points are the columns (up to 8), the same in every row; `emphasis` names the base-case row and column when the analysis has one |

Shared chart fields: `valueFormat` (`CURRENCY`, `NUMBER`, `PERCENT`, `MULTIPLE`; percent values are percentage points, so 21 prints 21%), `currency` (ISO code, default USD), `emphasis` (labels drawn in the accent color while the rest recede; name every mark the title's claim counts, so "Five rounds hold half the capital" emphasizes five bars), `marker` (up to three reference lines: `label`, `value`). A value the source does not disclose is `null`; it is never drawn as zero. A year in which the record holds no round is also `null`; `0` is written only when a source states that nothing was raised.

A bridge and a sensitivity grid, the two forms most reports get wrong:

```exhibit
{ "id": "ebitda-bridge", "title": "Add-backs lift EBITDA from $412K to $477K", "subtitle": "Trailing twelve months, USD",
  "chart": { "type": "WATERFALL", "valueFormat": "CURRENCY",
    "series": [ { "name": "Bridge", "point": [
      { "label": "Reported EBITDA", "value": 412000, "total": true },
      { "label": "Owner salary above market", "value": 96000 },
      { "label": "One-time legal settlement", "value": 54000 },
      { "label": "Replacement general manager", "value": -85000 },
      { "label": "Adjusted EBITDA", "value": 477000, "total": true } ] } ] },
  "source": "Bank statements and seller profit and loss statement", "asOfDate": "2026-11",
  "note": "Each add-back is traced to a bank statement line; see the reconciliation table." }
```

```exhibit
{ "id": "return-grid", "title": "At a 4.0x entry multiple, only a 4.5x exit reaches 25%", "subtitle": "Five-year internal rate of return",
  "chart": { "type": "MATRIX", "valueFormat": "PERCENT", "xLabel": "Exit multiple", "seriesLabel": "Entry multiple", "emphasis": ["3.5x", "4.0x"],
    "series": [
      { "name": "3.0x", "point": [ { "label": "3.5x", "value": 33 }, { "label": "4.0x", "value": 37 }, { "label": "4.5x", "value": 40 } ] },
      { "name": "3.5x", "point": [ { "label": "3.5x", "value": 25 }, { "label": "4.0x", "value": 29 }, { "label": "4.5x", "value": 32 } ] },
      { "name": "4.0x", "point": [ { "label": "3.5x", "value": 18 }, { "label": "4.0x", "value": 22 }, { "label": "4.5x", "value": 25 } ] } ] },
  "source": "Model output", "asOfDate": "2026-11" }
```

Chart rules the check enforces or the reader will notice:

- A waterfall's closing total must equal the opening total plus the changes; the check reports the difference.
- Bars measure from zero. Use `LINE` for a log scale and never two value axes in one chart: make two exhibits.
- At most four series. Fold the rest into "Other" or split the exhibit.
- Rank bars largest first unless the order itself is the message (stages, years).
- Plot only values you can source. Mark estimates in the subtitle or note, and state what a derived value was derived from.
- A single value is not a chart: state it in the text or a table, or draw it as a `marker` on a related chart.
- The title must be true of the marks: recompute every number and count it states from the exhibit's own values.
- An exhibit never splits across pages. One that does not fit under its paragraph moves to the top of the next page and the text that follows fills the space, so cite every exhibit in the text as `{exhibit:<id>}`. A section that opens with an exhibit keeps it under the heading and needs no citation.

## 4. Frameworks the renderer draws

- **SWOT.** A section whose title contains "SWOT" with `### Strengths`, `### Weaknesses`, `### Opportunities`, `### Threats`, each followed by a list, prints as a four-quadrant exhibit in that section, numbered and without a second title.
- **Five forces.** A section whose title contains "Five Forces" with a table of `Force | Rating | Rationale` (rating Low, Medium, or High) prints as a ruled table in that section, titled with the forces that rate high ("Rivalry and buyer power rate high"). Put a force's direction of change in its rationale as a clause.
- **Quoted-evidence figures.** A `figure` exhibit (`COMPARISON`, `TIMELINE`, `FLOW`, `METRIC`) holds verbatim excerpts, each with the number of the source it quotes: `{ "type": "TIMELINE", "title": "...", "entry": [ { "label": "2024-06", "cell": [ { "excerpt": "Opened the Austin plant", "citation": 2 } ] } ] }`. Use it for dated milestones and process steps; use a `chart` for numbers. A `COMPARISON` whose column quotes at least two comparable amounts or ranges (`6.5x`, `$1B-$2B`) also draws that column as a bar or range chart above the quoted table. A `TIMELINE` label in ISO form prints as a short date (`2012-09` prints "Sep 2012"); write each entry as a clause that names who acted ("TriNet acquired Zenefits for $209 million").

## 5. Check, render, look

These instructions need `aventure` 0.8.584 or later; `aventure --version` prints the installed version, and an `unknown option '--check'` error means the CLI must be updated (the `aventure` skill names the install command).

1. **Check.** `aventure research report pdf --input report.md --check --json` validates the file without rendering and prints one object with `ok`, `summary`, `warnings`, and `counts`; without `--json` a clean file prints only `null`. It needs no browser. An error names the path and the fix (`section "Valuation" exhibit block 2 ... expected number or null at ...value`). Warnings name what an analyst would send back: a missing verdict or key points, more than four headline figures or one written in words, exhibits without a source or as-of date, titles that are labels, citation numbers with no source, sources never cited, figures stated without a citation, bracketed notes that are not basis tags, yearly columns that skip a year, promotional wording, a bridge that does not sum, a table row with more cells than its header, a `report` block below the top of the file. Fix every warning or state in the report why it stands.
2. **Render.** `aventure research report pdf --input report.md --out report.pdf`; rendering needs Chrome or Chromium on the machine (Google Chrome on macOS, a `chromium` or `google-chrome` on the PATH, or a Playwright Chromium). Add `--entity-slug <slug>` (or `--person-slug <slug>`) to append aVenture's stored records as record sections: funding history with charts, leadership, comparable companies, reported facts. Pass `--no-entity-exhibits` (or set `"entityExhibits": false` in the fenced `report` block) to retain stored entity metadata on the cover while omitting those stored company record exhibits.
3. **Look.** Read every page of the PDF with whatever can show PDF pages: a viewer, a tool that reads PDF pages, or `pdftoppm -png -r 110 report.pdf page` where poppler is installed. When nothing can show the pages, say so in the hand-off and do not call the pages checked. Check that each exhibit sits beside the text that cites it, no label is cut off, and no table breaks mid-row. A report that has not been looked at is not finished.

JSON input (`--input report.json`) takes the same fields as the report block plus `markdown` (the body) or `section`, and `exhibit`; use it when a program assembles the report.

## 6. Without a local shell (hosted MCP / ChatGPT)

When running through the hosted MCP server in ChatGPT or another chat host with no local shell, never tell the user to run local `aventure` CLI commands they do not have, and do not dump raw fenced `report` or `exhibit` JSON blocks as the final answer unless the user explicitly asks for the portable `report.md` source file. Deliver the same report directly in the response, opening with the as-of line (`aventure-cookbook` §10 Write the Report):

- **Opening summary.** Lead with the one- or two-sentence executive verdict, followed by a compact headline metrics strip or 4-column summary table (exact number, unit, period, and source basis), then three to five cited key points.
- **Tables as primary exhibits.** Build every exhibit from Sections 2 to 4: they own the finding-first title, the subtitle that names measure, unit, and period, the note, the column and unit rules for tables, how missing values are written, and the choice of chart. Where the PDF prints `Exhibit N`, the title, and the subtitle, write the title in bold above the table, the subtitle as one line under it, and `Source: ... As of YYYY-MM.` directly below.
- **Visual charts (when the host can render charts or HTML).** If Python / Code Interpreter (matplotlib) or HTML/SVG rendering is available, render charts in the PDF's restrained palette, choosing chart types by Section 3:
  - White canvas (`#FFFFFF`), generous margins and whitespace, subtle hairline horizontal gridlines (`#E2E8F0`), top and right spines removed, and tabular numerals.
  - Deep slate ink (`#0A2540` for titles and totals, `#1A202C` for labels, `#646C83` for axes and captions), one muted blue accent (`#205F9D`) for the emphasized subject or a single series, muted gray (`#AEB7C7`) for background/peer marks, and muted rust (`#C3410E`) only for negative waterfall steps or declines. When series are the subject, use this fixed order and never go past the fourth: blue `#205F9D`, amber `#C97A1E`, teal `#2A9D8F`, violet `#8E5BA8`. A grid or heat map shades from light to dark in `#E4ECF5`, `#BFD2E6`, `#8FB0D3`, `#5C8CBD`, `#205F9D`.
  - The same finding-first title, subtitle, and note as the table form (Section 2), direct data labels on bars or key points, no decorative clutter (no 3D effects, heavy borders, drop shadows, or redundant legends), and `Source:` plus as-of date in the footer.
- **Chart fallback when no image renderer exists.** Present the exact underlying chart data as a clean, numbered Markdown table under the same title, subtitle, note, and source line.
- **Provenance and hand-off.** Keep verified facts (`[Observed]` or `[n]`) visibly separated from computed figures (`[Derived]` or `[Estimate]`) in both tables and chart notes. Close with the Gaps register and numbered `## Sources` list, and state once in the hand-off that local PDF rendering was not run in this environment (offering the portable `report.md` only if the user wants to render a PDF locally with `aventure research report pdf`).
