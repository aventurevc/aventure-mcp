# Data Quality and Evidence for Company, Person, and Sector Reports

This file owns three things the report skills share: how to clean stored funding rows before charting them, how to state a correction, and what evidence replaces filings when the subject is private. The person and sector skills point here instead of restating it.

## Stored funding rows

Read `entities fundraise-rounds list --entity-id "<id>"` (`listEntityFundraiseRounds`) and judge each row before it enters an exhibit.

1. **Duplicates.** Two rows for one company with the same stage label, or an unlabeled row and a labeled row, dated in the same month with equal amounts or one blank amount, are one financing. Keep the row that has the amount and the day-precision date. List each dropped row in the gaps register with its stored values.
2. **Totals.** `fundingDetail.totalRaised` is a lead, not a fact. Recompute the total from the retained rows. When the recomputed total differs from the stored one, show both in the exhibit note and explain the difference (duplicates removed, non-financing rows excluded, currency conversion).
3. **Rows that are not equity raises.** Rows labeled Acquisition, Secondary Market, Tender, Corporate Round, Grant, Debt, Undisclosed, or a stage that reads "None" are not equity raised. A SPAC merger or acquisition priced at a pre-money value is a liquidity event, not a round. Chart equity as one series; show debt and grants as separate series or in a table; keep the others out of "raised" totals and say what was excluded.
4. **Tenders and secondaries.** A tender offer or secondary sale sets a valuation reference at its date. Plot it in the valuation history labeled "Tender" or "Secondary", never as a round, and leave the Post-Money cell of the funding table blank for it. Write the amount sold only when a source states it.
5. **Valuation conflicts.** When the stored post-money value disagrees with the stored revenue multiple times its revenue, or with press, show every figure with its source in one table and headline the one with a primary source (the company or a filing). Without a primary source, headline the figure that two independent outlets give; mark the other "conflicting" in the gaps register. Never average.
6. **News newer than the stored round.** Report the stored round as the last round aVenture records and add the reported round as a row marked "not in aVenture" with its source (`aventure-cookbook` §2 step 4). Valuations from different dates go in different rows.
7. **Currency.** Each row carries its native currency and amount; `totalRaisedUsd` converts at a rate the record does not state. Chart one currency per exhibit. Convert native amounts at the rate on the announcement date, name the rate source in the exhibit note, or show native amounts in separate exhibits.
8. **Dates.** Many dates are month precision. Chart by year or month and never invent a day.
9. **Revenue estimates.** Stored revenue estimates are dated to a round, not to a fiscal period. Label each "stored estimate, dated <date>, period not stated" and keep it in a different series from company-stated fiscal-year revenue.
10. **Absent rows.** "None stored in aVenture" is not "none exist". Write "none stored in aVenture; none found in <sources searched>".

## Stating a correction

When the report restates a stored figure, say so where the figure appears: the stored value, the corrected value, the reason, and the source. When a total is reconciled from several changes (duplicates removed, rows excluded, conversions), show it as a `WATERFALL` from the stored total to the corrected total.

## Other stored records

- **Research snippets** (`entities research-snippets list`) are dated hypotheses. Open the page each cites. A snippet whose cited page does not state the claim is dropped, not repeated.
- **Headquarters.** `headquartersAddressId` identifies the headquarters address even when that address row has `isHq: false`. Confirm against the company's own site.
- **Peers.** Stored competitor rows are curated leads and similar-company rows are ranked leads; both include companies outside the subject's buyer job. Keep a peer only when its own site shows the same buyer and job. Peers aVenture does not hold (listed primes, for example) come from their filings through `lookupSecCompany` or their investor-relations pages, with the date of each figure.
- **Headcount.** `entities employee-counts list` can hold two points. Show two dated values in a table; plot a series only with three or more points.
- **Hidden records.** A read can warn that records are hidden from the public surface. Cite only public pages; for a record without a public page, cite the company's own site.

## Evidence when the subject is private

No filing exists, so the ladder is: (1) the company's own primary pages (site, pricing, documentation, letters, press releases); (2) registries and regulators: SEC Form D filings (`https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&company=<name>&type=D`), state corporate records, federal award records, court dockets, patent assignments; (3) dated reporting from established outlets, counted once when syndicated; (4) aVenture stored rows and snippets, which point to sources and are checked against them; (5) analyst and publisher estimates, labeled by publisher.

- **Read status.** Mark each source as opened or as a search summary in its Sources line. A search summary is a model-written digest, not a page. A figure that rests only on summaries, or on one outlet relaying one company statement, stays out of the verdict and the headline metrics; it appears in the text with its label and in the gaps register.
- **Pages that do not render.** A page that returns only its title is unread. Try the company's press release, an archived copy, or a second outlet quoting the document; otherwise record it as unreachable.
- **Specialist lenses.** Each report section names its lens skill in `company-research-report` §4. A mandatory lens that cannot finish in the available budget is reduced to its input ledger and the section states what was not done.
