# Data Quality and Evidence for Company, Person, and Sector Reports

This file owns three things the report skills share: how to clean stored funding rows before charting them, how to state a correction, and what evidence replaces filings when the subject is private. The person and sector skills point here instead of restating it.

## Stored funding rows

Read `entities fundraise-rounds list --entity-id "<id>"` (`listEntityFundraiseRounds`) and judge each row before it enters an exhibit.

1. **Duplicates.** Two rows for one company with the same stage label, or an unlabeled row and a labeled row, dated in the same month with equal amounts or one blank amount, are one financing. Keep the row that has the amount and the day-precision date. Record which rows were excluded and why in working notes.
2. **Totals.** `fundingDetail.totalRaised` is a lead, not a fact. Recompute the total from the retained rows. Explain what the total counts in the exhibit note, such as equity only or the currency conversion used. If the correction is material to the conclusion, show it as described below.
3. **Rows that are not equity raises.** Rows labeled Acquisition, Secondary Market, Tender, Corporate Round, Grant, Debt, Undisclosed, or a stage that reads "None" are not equity raised. A SPAC merger or acquisition priced at a pre-money value is a liquidity event, not a round. Chart equity as one series; show debt and grants as separate series or in a table; keep the others out of "raised" totals and say what was excluded.
4. **Tenders and secondaries.** A tender offer or secondary sale sets a valuation reference at its date. Plot it in the valuation history labeled "Tender" or "Secondary", never as a funding round, and leave the valuation-after-the-round cell of the funding table blank for it. Write the amount sold only when a source states it.
5. **Valuation conflicts.** When figures disagree and the difference matters, put comparable figures and their sources in one table. Use the figure from the company or filing as the main figure. Without a primary source, attribute a figure to the two independent outlets that give it. Do not average conflicting figures.
6. **Later funding announcements.** Include later rounds with their dates and sources (`aventure-cookbook` §2 step 4). Valuations from different dates go in different rows.
7. **Currency.** Each row carries its native currency and amount; `totalRaisedUsd` converts at a rate the record does not state. Chart one currency per exhibit. Convert native amounts at the rate on the announcement date, name the rate source in the exhibit note, or show native amounts in separate exhibits.
8. **Dates.** Many dates are month precision. Chart by year or month and never invent a day.
9. **Revenue estimates.** Stored revenue estimates are dated to a round, not to a fiscal period. Name the publisher and the estimate date, state that the period is unspecified, and keep the estimate separate from company-reported fiscal-year revenue.
10. **Absent rows.** Keep empty reads in working notes. Show only supported amounts; lack of a funding record does not establish that the company raised nothing.

## Stating a correction

When correcting a figure that matters to the reader, give the earlier figure, the corrected figure, the reason, and the source beside the finding. For example, say that two announcements describe one round or that the earlier total included debt. If several material adjustments change the total, a `WATERFALL` can show how it changes. Keep routine cleanup of stored rows in working notes.

## Other stored records

- **Research snippets** (`entities research-snippets list`) are dated hypotheses. Open the page each cites. A snippet whose cited page does not state the claim is dropped, not repeated.
- **Headquarters.** `headquartersAddressId` identifies the headquarters address even when that address row has `isHq: false`. Confirm against the company's own site.
- **Peers.** Stored competitor rows are curated leads and similar-company rows are ranked leads; both include companies outside the subject's buyer job. Keep a peer only when its own site shows the same buyer and job. Peers aVenture does not hold (listed primes, for example) come from their filings through `lookupSecCompany` or their investor-relations pages, with the date of each figure.
- **Headcount.** `entities employee-counts list` can hold two points. Show two dated values in a table; plot a series only with three or more points.
- **Hidden records.** A read can warn that records are hidden from the public surface. Cite only public pages; for a record without a public page, cite the company's own site.

## Evidence when the subject is private

When periodic public-company filings do not exist, check (1) the company's own site, prices, documentation, letters, and announcements; (2) registries and regulators: SEC Form D filings (`https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&company=<name>&type=D`), state corporate records, federal award records, court dockets, and patent assignments; (3) dated reporting from established outlets, counted once when syndicated; (4) aVenture records, which point to sources and are checked against them; (5) analyst and publisher estimates, labeled by publisher.

- **Sources to cite.** Cite pages you read, not search summaries. If a figure comes from only one outlet relaying a company statement, keep it out of the verdict and headline figures. Attribute it to the company and cite the outlet if the figure matters to the reader.
- **Pages that do not render.** A page that returns only its title is unread. Try the company's release, an archived copy, or an outlet quoting the document. Record access and read status in working notes under `aventure-cookbook` §11.
- **Specialist analysis.** When the research required by `company-research-report` §3 is incomplete, keep supported findings and handle material unknowns under `aventure-cookbook` §10 step 11.
