---
name: dataroom-financial-diligence
description: "Builds an acquisition diligence report from a seller or broker data room: quality of earnings, bank-statement P&L reconstruction against the seller P&L, revenue rebuilt from membership or customer counts and list prices, the coach or staff schedule priced against payroll, owner add-backs and pro-forma cost cuts in an SDE bridge, and SBA and seller-note financing with DSCR and levered IRR sensitivity. Use when a user shares a data room (Google Drive folder, local directory, or virtual data room) and wants to know what a small or mid-size business really earns and what it can bear to pay. Produces a Markdown report file and a PDF."
metadata:
  title: Data Room Financial Diligence
---

# Data Room Financial Diligence

Produce an acquisition diligence, Quality of Earnings (QoE), and levered IRR report from a seller or broker data room (Google Drive folder, local directory, or virtual data room) in Amp, ChatGPT (connected via `https://mcp.aventure.vc/mcp`), Claude, or the `aventure` CLI. The method applies to any operating business, small or lower-middle-market buyout (service businesses, fitness studios, clinics, trades, B2B services, retail, or small industrials).

The deliverable is one Markdown report file in the format defined by `company-research-report/references/tables-and-visuals.md`, printed to a PDF. That file also owns the exhibit formats, the check, the render, and the page review. The financial model writes most of the file; you add the judgment it cannot make.

Load both companion references in this skill before extracting numbers or modeling returns:
- `references/pnl-and-revenue-reconciliation.md` - Stages 1-4: data room completeness audit, line-by-line bank-statement cash-basis P&L reconstruction, seller P&L variance diff, bottoms-up revenue triangulation with confidence scoring, and staff/coach schedule & pay-rate audit.
- `references/sde-addbacks-and-irr-model.md` - Stages 5-7: Baseline SDE vs. Pro-Forma SDE bridge rules, deterministic SBA 7(a) / seller-note / Levered IRR sensitivity equations, `aventure research report model` input contract, the command line and its output files, and the `WATERFALL` and `MATRIX` exhibits the model writes.

When the target or its regional/national comparables also have records in aVenture, read `aventure` and `aventure-cookbook` to supplement data room evidence with structured market, peer, or leadership checks (`format: "json"` in MCP, `--data` in CLI).

## 1. Non-Negotiable Diligence Principles

1. **Cash proves earnings; seller P&Ls are hypotheses until reconciled.** Never accept broker CIM summaries, seller-exported QuickBooks P&Ls, or verbal add-back claims at face value. Reconcile bank deposits and disbursements period-by-period against the seller P&L and federal tax returns before pricing the business.
2. **Triangulate revenue from three independent angles.** Always reconcile (a) bank operating deposits (adjusted cleanly for merchant processing fees and non-operating inflows), (b) seller-provided P&L / tax revenue, and (c) bottoms-up implied revenue from customer/membership/POS exports times published list pricing. Assign an explicit Revenue Confidence rating (`HIGH`, `MEDIUM`, or `LOW`).
3. **Never silently blend buyer pro-forma cost cuts into seller-multiple SDE.** Buyers do not pay the seller 3.0x-4.0x for cost cuts the buyer must execute after closing. Separate **Baseline SDE** (verified historical owner benefit minus replacement labor for owner-worked shifts) from **Pro-Forma SDE** (Baseline SDE plus buyer-controlled cost cuts), and model every multiple under both `WITHOUT_CUTS` and `WITH_CUTS`.
4. **Price owner labor honestly.** If the owner teaches classes, manages the front desk, runs jobs, or handles sales/dispatch without a market-rate W-2 replacement, deduct market replacement labor (including employer payroll tax burden) in Baseline SDE or explicitly state the required buyer full-time operating hours.
5. **Surface every gap, OCR limitation, and covenant breach.** Missing months, scanned image PDFs requiring OCR, commingled personal/entity accounts, 1099 misclassification risks, and any financing scenario with Minimum DSCR below `1.25x` must appear in the verdict, the key points, and the risk section.
6. **Zero fabricated figures.** Every dollar figure, count, rate, and percentage must cite the exact data room filename, statement period, tab/page number, or formula derivation. Label missing records `Not provided` or `Unverified` with exact seller diligence requests.

## 2. Seven-Stage Acquisition Diligence Workflow

Execute Stages 1-7 in order; do not jump to valuation multiples before Stages 2-5 reconcile.

1. **Stage 1 - Data Room Ingestion & Document Completeness Matrix:** Inventory every folder and file across Google Drive, local storage, or a virtual data room into seven governed document classes (bank/card statements, seller P&L & tax returns, membership/billing/POS exports, published pricing sheets, staff/coach schedules & pay rates, payroll registers & 941/W-3/1099 filings, and leases/vendor invoices). Flag missing months, scanned PDFs needing OCR/extraction, and commingled accounts (`references/pnl-and-revenue-reconciliation.md` Section 1).
2. **Stage 2 - Cash-Basis P&L Reconstruction & Seller P&L Variance Diff:** Extract and classify every bank deposit and disbursement, excluding owner contributions, loan proceeds, owner draws, debt service, and internal transfers from operating lines. Build a monthly + T24M/T12M cash-basis P&L and diff each line against the seller P&L over the months both sources cover, flagging unexplained revenue variance, unrecorded cash expenses, and timing differences against explicit materiality thresholds (`references/pnl-and-revenue-reconciliation.md` Section 2).
3. **Stage 3 - Bottoms-Up Revenue Triangulation & Confidence Scoring:** Multiply active customer/membership tier counts from billing/POS exports by published list pricing, adjusting explicitly for freezes, grandfathered plans, promotional discounts, churn/prorations, drop-ins, and ancillary/training add-ons. Reconcile implied bottoms-up revenue against both seller P&L revenue and gross/net bank deposits, and assign a `HIGH`, `MEDIUM`, or `LOW` Revenue Confidence score (`references/pnl-and-revenue-reconciliation.md` Section 3).
4. **Stage 4 - Staff / Coach Schedule & Pay-Rate Audit:** Audit schedules, class/session volume, pay rates (per-class, hourly, salaried, W-2 vs. 1099 burden), and capacity utilization. Reconcile implied labor cost against bank payroll disbursements and P&L payroll, flag 1099 misclassification exposure, and quantify unrecorded owner-worked shifts requiring replacement labor (`references/pnl-and-revenue-reconciliation.md` Section 4).
5. **Stage 5 - Owner Add-Backs & Pro-Forma Cost Cuts Schedule:** Build a line-by-line bridge from Reported Net Income to **Baseline SDE** (verified hard add-backs minus replacement labor) and separately to **Pro-Forma SDE** by layering buyer-controlled cost cuts (e.g., eliminating a $4,000/yr outside accountant or redundant SaaS). Assign every adjustment a verification tier (`verified`, `partial`, or `unverified`) (`references/sde-addbacks-and-irr-model.md` Section 1).
6. **Stage 6 - Deterministic IRR & Acquisition Financing Sensitivity Model:** Evaluate acquisition pricing, debt capacity, and equity returns across **Earnings Basis** (`T24M` annualized average vs. `T12M` SDE), **Entry Price Multiple** (`2.5x`, `3.0x`, `3.5x`, `4.0x`, or custom grid), and **Pro-Forma Toggle** (`WITHOUT_CUTS` vs. `WITH_CUTS`). With a shell, run `aventure research report model --input diligence-input.json --out-json diligence-model.json --out-md report.md --pdf report.pdf`: `diligence-model.json` holds every computed number and `report.md` is a complete report file. The command's `warnings` are the model's cautions to you and are not printed in the report. Without a shell (ChatGPT through the hosted MCP server), the model command cannot run: when the host has a code tool, compute the figures from the equations in `references/sde-addbacks-and-irr-model.md` Section 2 and show them as tables under Section 6 of `company-research-report/references/tables-and-visuals.md`; with no code tool, compute only what can be shown inline with its working and mark the rest not computed. Tell the user that the model command and its PDF need the `aventure` CLI.
7. **Stage 7 - Judgment, Check, and PDF:** Add what the model cannot decide (the proceed, re-trade, or pass recommendation and its conditions, lease and working capital risks, the gap register and seller questions), and tie every figure to a numbered data room source or a basis tag. With a shell, edit `report.md` and keep each `{exhibit:<id>}` citation when you rewrite a paragraph and cite any exhibit you add, because an exhibit that does not fit its page moves to the next; then check, render, and read every page as Section 5 of `company-research-report/references/tables-and-visuals.md` directs (`aventure research report pdf --input report.md --check --json`, clear every warning, then `--out report.pdf`). Without a shell, write these additions into the chat report under Section 6 of `tables-and-visuals.md`; there is no `report.md` to edit and no check or PDF to run. The exhibits and their shapes are in `references/sde-addbacks-and-irr-model.md` Section 3.

## 3. Standard Acquisition Diligence Report Outline

Lay the report file out in this order so an investment committee, search-fund investor, or SBA lender can underwrite from page 1. The model writes the first page and items 2-7 and 10; you add items 8 and 9, the recommendation, and the conditions.

**First page (the opening `report` block and `## Key points`):**

1. **Verdict and headline figures** - `title` is the target name; `subtitle` holds entity type, location, and industry; `asOfDate` is the as-of date. `executiveVerdict` is one or two sentences: the proceed, re-trade, or pass recommendation, then the binding financing or operational constraint or the top closing condition. `metric` holds at most four headline figures; the model fills it with Baseline SDE, the purchase price at the entry multiple nearest 3.0x, the levered IRR at that price, and the minimum debt coverage. The model's verdict states its result; replace it with your recommendation. Three to five key points follow, one sentence each with its citation: cash earnings quality, the data room coverage window, and the largest gap or deal-breaker. T24M average Baseline SDE and the implied entry multiple range go in the body.

**Sections the model writes:**

2. **Data room inventory and document completeness** - coverage table across all seven document classes (the model prints it last, beside the sources it numbers), missing months, OCR or scanned PDF flags, commingled account notes.
3. **Cash-basis P&L reconstruction and seller P&L variance** - monthly revenue as a line chart with one line per source that has at least two months; the T12M profit and loss by line, with bank less seller on each line over the months both sources cover; and the bank activity left out of operating earnings (owner draws, transfers, debt service, capital spending). Monthly detail and the T24M window are in `diligence-model.json`. Add the timing versus structural diagnosis of each material gap.
4. **Bottoms-up revenue triangulation and unit economics** - active tier and pricing build (revenue build table), freezes, discounts, and ancillary adjustments, gross-to-net merchant fee reconciliation, and the `HIGH`, `MEDIUM`, or `LOW` Revenue Confidence justification.
5. **Labor, schedule, capacity, and owner dependency** - staff schedule table, implied versus bank versus P&L payroll, W-2 and 1099 burden and misclassification check, capacity utilization, and owner-worked shift replacement cost.
6. **SDE quality of earnings bridge (Baseline SDE and Pro-Forma SDE)** - one owner-earnings `WATERFALL` on the basis the report leads with (net income, add-backs credited, replacement labor, Baseline SDE, buyer cost cuts, Pro-Forma SDE) and the schedule of every add-back and buyer cost cut with the amount claimed, the amount credited, and its support. Add the reasoning behind each contested item's verification tier (`verified`, `partial`, `unverified`).
7. **Acquisition financing, DSCR, and levered IRR sensitivity** - sources and uses and the yearly cash to the buyer for the headline case, the levered IRR grid (`MATRIX`) across entry multiples and cases, the lowest debt coverage at each entry multiple as bars against the 1.25x lender floor with the cases below it named, and the table of every financing case.

**Judgment sections you add:**

8. **Lease, working capital, legal and operational risks, and re-trade levers** - lease assignment and renewal terms, deferred revenue or prepaid package liability (working capital peg impact), customer and instructor concentration, and concrete price or structure adjustments (seller note standby, earnout, escrow holdback).
9. **Diligence gap register and seller questions** - ranked open questions tied to specific variance amounts, required source documents, and whether each is a pre-LOI or closing condition item.

**Last:**

10. **Sources** - the `## Sources` list `[1]..[N]`, one line per data room document with its file path, statement dates, tabs, and pages (plus public or aVenture URLs if external benchmarks were used).

## 4. Quality & Presentation Standards

- Keep Markdown tables to eight columns or fewer, with plain figures: currency (`$124,500`), percentage (`14.2%`), multiple (`3.0x`), and date (`YYYY-MM`). Report formatting, exhibit fields, and the rules the renderer applies are in `company-research-report/references/tables-and-visuals.md`.
- Use plain ASCII hyphens (`-`) for numeric ranges and punctuation, and keep normal business and financial terms in plain text (backticks only for CLI commands, flags, and enum labels).
- Avoid filler adjectives ("strong cash flows", "attractive margins", "solid upside"); state exact dollar amounts, variance percentages, DSCR coverage ratios, and the named data room source.
