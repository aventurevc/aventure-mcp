# SDE Add-Back Bridge, Deterministic IRR & Financing Model, and Report Exhibits

This companion reference governs **Stages 5 through 7** of `dataroom-financial-diligence`: separating verified Baseline SDE from buyer-controlled Pro-Forma Cost Cuts, computing exact acquisition financing and Levered IRR sensitivity grids (via CLI or deterministic equations in shell-free runtimes such as ChatGPT MCP), and the model command with the output files and exhibits it writes into the report file.

---

## 1. Stage 5 - Owner Add-Backs & Pro-Forma Cost Cuts Schedule

Build an auditable, two-stage earnings bridge starting from **Bank-Reconciled Operating Net Cash Income** (cross-checked against Seller P&L and Tax Returns). Never start from an unverified broker "Adjusted EBITDA" headline.

### 1.1 Separation Rule (Baseline SDE vs. Pro-Forma SDE)

- **Baseline SDE (Seller-Earning Power - Multiple Applied Here):** Represents the historical, transferable pre-debt, pre-tax cash flow generated for one full-time owner-operator (or absentee owner after replacement labor) under the business's verified operating cost structure:
  ```
  Baseline_SDE = Reconciled_Net_Income
                 + Interest_Expense
                 + Income_Tax_Expense
                 + Depreciation_and_Amortization
                 + Verified_Owner_Compensation_and_Payroll_Tax
                 + Verified_Hard_Addbacks
                 - Replacement_Labor_Adjustment
                 - Unrecorded_Bank_Operating_Expenses
  ```
- **Pro-Forma SDE (Post-Close Buyer Optimization - Modeled Separately):** Layers specific, quantified **Buyer-Controlled Pro-Forma Cost Cuts** on top of Baseline SDE:
  ```
  Pro_Forma_SDE = Baseline_SDE + Sum(Buyer_Pro_Forma_Cost_Cuts)
  ```
- **Strict Pricing Rule:** **Never silently blend buyer pro-forma cost cuts into the seller's valuation SDE.** A buyer does not pay the seller 3.0x-4.0x for savings the buyer creates after closing (for example, terminating a `$4,000/yr` outside accountant and taking bookkeeping in-house, canceling redundant SaaS seats, or renegotiating a merchant processing tier). Always report both `WITHOUT_CUTS` (Baseline SDE) and `WITH_CUTS` (Pro-Forma SDE) side-by-side in the sensitivity matrix so the buyer sees (a) what the business earns as-is and (b) equity upside/DSCR cushion from buyer execution.

### 1.2 Add-Back Verification and What the Model Credits

Give every seller-claimed add-back one `verification` value. The model credits a share of the claimed amount by that value and prints the amount it left out:

| `verification` | Standard of proof | Credited to Baseline SDE | Examples |
|---|---|---|---|
| `verified` | Bank or card statement plus invoice, W-2, or receipt proving the cost is personal or will not recur | 100% | Single-owner W-2 salary and employer FICA; personal vehicle lease not used for business; owner family health insurance; one-time legal settlement or flood repair with invoice |
| `partial` | Plausible but incomplete support: missing receipts, mixed business and personal spend, or a "one-time" cost that recurs | 50%, unless `includedRatio` sets the share the documents support | Unitemized meals and travel on the business card; a "one-time" website redesign every 18 months; a family member on payroll whose hours are unverified |
| `unverified` | No support, a normal ongoing operating cost, a non-cash bookkeeping plug, or spend that produces revenue | 0% | Routine equipment repairs, ongoing marketing, software subscriptions, staff bonuses, unbanked "cash sales" claims |

`includedRatio` (0 to 1) overrides the default share for any `verification` value. Set it only when a document supports that exact split, and say which in `note`; the note prints beside the item in the report. Buyer cost cuts are credited in full whatever their `confidence`; the confidence prints beside each cut, so list only cuts you would defend to a lender.

### 1.3 Illustrative SDE & Pro-Forma Bridge (Fitness Studio Example)

| Bridge Line Item | T24M Annualized ($) | T12M ($) | Verification Tier | Evidence & Basis |
|---|---|---|---|---|
| Seller Provided Net Income | $158,400 | $173,900 | Starting Point | QuickBooks monthly P&L [2] |
| Less: Unexplained Revenue Overstatement | -$1,050 | -$2,100 | `verified` (QoE) | Bank vs. P&L revenue diff [1][2] |
| Less: Unrecorded Sub-Coach & Maintenance Cash Outflows | -$9,800 | -$12,400 | `verified` (QoE) | Bank Zelle/maintenance disbursements [1] |
| **Bank-Reconciled Operating Net Cash Income** | **$147,550** | **$159,400** | **Reconciled Base** | Matches bank roll-forward [1] |
| Plus: Interest, Taxes, Depreciation & Amortization | $11,200 | $10,600 | `verified` | Tax return Form 1120-S & loan stmt [2] |
| Plus: Owner W-2 Salary & Employer Payroll Tax | $48,000 | $52,000 | `verified` | Gusto W-3 / 941 registers [6] |
| Plus: Personal Auto & Health Insurance Paid via LLC | $14,400 | $14,400 | `verified` | Bank statements & policy bills [1][7] |
| Plus: One-Time HVAC Compressor Replacement (2025) | $4,250 | $0 | `verified` | Vendor invoice (non-recurring) [7] |
| Less: Replacement Labor (10 Owner Classes/Wk, Semi-Absentee) | -$26,200 | -$26,200 | `verified` (QoE) | Coach schedule ($45/class * 52 * 1.12) [5] |
| **Baseline SDE (Without Pro-Forma Cuts)** | **$199,200** | **$210,200** | **Underwriting Base** | **Multiple applied here** |
| Plus: Pro-Forma Cut - Eliminate Outside Accountant | +$4,000 | +$4,000 | Buyer Action | Bank CPA invoices ($333/mo) [1][7] |
| Plus: Pro-Forma Cut - Consolidate Redundant SaaS & Card Rate | +$5,400 | +$5,400 | Buyer Action | Software invoices + Stripe quote [1][7] |
| **Pro-Forma SDE (With Buyer Cost Cuts)** | **$208,600** | **$219,600** | **Pro-Forma Upside** | Modeled separately in `WITH_CUTS` |

---

## 2. Stage 6 - Deterministic IRR & Acquisition Financing Sensitivity Model

### 2.1 CLI Execution Path (Preferred When Shell Is Available)

Save the structured model input to `diligence-input.json` (contract in Section 3.1) and execute:

`aventure research report model --input diligence-input.json --out-json diligence-model.json --out-md report.md --pdf report.pdf`

This command deterministically computes every cell of the sensitivity matrix (`T24M` vs. `T12M` x Entry Multiples x `WITHOUT_CUTS` vs. `WITH_CUTS`) and flags every `< 1.25x` DSCR breach. Its three outputs are described in Section 3.2.

### 2.2 The Model's Equations (For a Runtime With No Shell)

Without shell access (ChatGPT through the hosted MCP server), compute each case with the equations the command uses, and round only for display.

1. **Price and funding at closing.** The price is always set on Baseline SDE. Buyer cost cuts change cash flow after closing, never the price.
   ```
   Purchase_Price = max(0, Baseline_SDE * Entry_Multiple)
   SBA_Loan       = Purchase_Price * sbaLoanPct
   Seller_Note    = Purchase_Price * sellerNotePct
   Closing_Costs  = Purchase_Price * closingCostPct
   Buyer_Equity   = Purchase_Price - SBA_Loan - Seller_Note + Closing_Costs + workingCapitalUsd
   Operating_SDE  = Pro_Forma_SDE when the case includes buyer cost cuts, otherwise Baseline_SDE
   ```
2. **Debt service, month by month.** Each loan amortizes with a level monthly payment at one twelfth of its annual rate (`r = rate / 12`, `N = 12 * termYears`):
   ```
   Monthly_Pmt = P * r * (1 + r)^N / ((1 + r)^N - 1)     [P / N when r = 0]
   Interest_m  = Balance * r
   Principal_m = min(Balance, max(0, Monthly_Pmt - Interest_m))
   ```
   A seller note on standby pays nothing for `sellerNoteStandbyYears`: its balance grows by `r` each month, and the grown balance then amortizes over the rest of its term. On a purchase with a seller note, the standby must be shorter than the term; the command refuses an input where it is not. A loan stops when its balance or its term runs out, and a loan with no principal or no term has no payment. A year's debt service is the interest and principal paid in its twelve months.
3. **Each year of the hold (`t = 1..holdYears`).**
   ```
   SDE_t            = Operating_SDE * (1 + annualSdeGrowthRate)^(t - 1)
   Debt_Service_t   = interest and principal paid on both loans in year t
   DSCR_t           = (SDE_t - annualCapexUsd) / Debt_Service_t
   Tax_t            = max(0, SDE_t - Interest_t - annualCapexUsd) * effectiveTaxRate
   Cash_to_Equity_t = SDE_t - annualCapexUsd - Tax_t - Debt_Service_t
   Min_DSCR         = the lowest DSCR_t
   ```
   A year with no debt service has no DSCR. A case breaches when `Min_DSCR` is below `dscrCovenantMin` (1.25 unless set) or when Baseline SDE is not positive.
4. **Exit, MOIC, and levered IRR.**
   ```
   Exit_SDE      = SDE_H, the owner earnings of the hold's last year
   Exit_Value    = max(0, Exit_SDE * Exit_Multiple)
   Exit_Proceeds = Exit_Value - the remaining balance of both loans
   CF_0          = -Buyer_Equity
   CF_t          = Cash_to_Equity_t, plus Exit_Proceeds in the last year
   MOIC          = (CF_1 + ... + CF_H) / Buyer_Equity
   Levered_IRR   = the rate k at which the sum of CF_t / (1 + k)^t is zero
   ```
   `Exit_Multiple` is the entry multiple unless `exitMultipleMatchesEntry` is `false` and `exitMultiple` is set. MOIC and IRR are not reported when Baseline SDE or buyer equity is not positive. IRR alone is also not reported when the cash flows never change sign. The model searches these yearly rates in order: -99.9%, -99%, -95%, -90%, then -80% to -10% in steps of ten, -5%, 0%, 2%, 5%, 8%, 10%, 15%, 20%, 25%, 30%, 40%, 50%, 75%, 100%, 150%, 200%, 300%, 500%, 1,000%, 2,000%, 5,000%. It reports a search rate at which the sum is zero; otherwise it solves between the two neighboring search rates where the sum changes sign, taking the pair whose midpoint is nearest 15% when there are several. It reports no IRR when the sum changes sign between no pair, which includes a sum that touches zero without crossing it; a spreadsheet's IRR function can return a rate there. The model deducts no selling cost at exit: state any exit fee you assume as a separate sensitivity, outside these figures.

When the user gives no financing terms, common SBA 7(a) starting points are an 80% SBA loan at 10.5% over 10 years, a 10% seller note at 7.0% over 5 years, 3.5% closing costs, a 1.25x minimum DSCR, a 5-year hold, and exit at the entry multiple. Put the terms you use in the report.

### 2.3 What the Grid Holds

The JSON's `sdeAndIrr.scenario` holds every combination of earnings basis, entry multiple, and cost-cut setting. The report's tables and charts, and the command's `financingCaseCount`, leave out a basis whose Baseline SDE is not positive and a with-cost-cuts case when there is no cut to apply, because it would repeat its baseline. This is the printed output for the test data room the model's own tests use: an 80% SBA loan at 10.5% over 10 years, a 10% seller note at 6.0% over 5 years with no standby, 3.0% closing costs, $15,000 of working capital, $5,000 a year of capital spending, 3% annual growth, a 25% tax rate, a 5-year hold, and exit at the entry multiple. Baseline SDE is $102,300 on T24M and $119,400 on T12M; buyer cost cuts add $4,000 a year.

| Case | Entry multiple | Purchase price | Buyer equity | Minimum DSCR | MOIC | Levered IRR |
|---|---|---|---|---|---|---|
| T12M baseline | 2.5x | $298,500 | $53,805 | 2.51x | 8.22x | 98.5% |
| T12M baseline | 3.0x | $358,200 | $61,566 | 2.09x | 7.13x | 78.6% |
| T12M baseline | 3.5x | $417,900 | $69,327 | 1.79x | 6.29x | 64.2% |
| T12M baseline | 4.0x | $477,600 | $77,088 | 1.57x | 5.62x | 53.5% |
| T12M with cost cuts | 2.5x | $298,500 | $53,805 | 2.60x | 8.72x | 104.0% |
| T12M with cost cuts | 3.0x | $358,200 | $61,566 | 2.16x | 7.61x | 83.5% |
| T12M with cost cuts | 3.5x | $417,900 | $69,327 | 1.85x | 6.75x | 68.6% |
| T12M with cost cuts | 4.0x | $477,600 | $77,088 | 1.62x | 6.06x | 57.6% |
| T24M baseline | 2.5x | $255,750 | $48,248 | 2.49x | 7.79x | 93.6% |
| T24M baseline | 3.0x | $306,900 | $54,897 | 2.08x | 6.81x | 75.2% |
| T24M baseline | 3.5x | $358,050 | $61,546 | 1.78x | 6.03x | 61.7% |
| T24M baseline | 4.0x | $409,200 | $68,196 | 1.56x | 5.40x | 51.6% |
| T24M with cost cuts | 2.5x | $255,750 | $48,248 | 2.59x | 8.36x | 99.8% |
| T24M with cost cuts | 3.0x | $306,900 | $54,897 | 2.16x | 7.34x | 80.7% |
| T24M with cost cuts | 3.5x | $358,050 | $61,546 | 1.85x | 6.54x | 66.7% |
| T24M with cost cuts | 4.0x | $409,200 | $68,196 | 1.62x | 5.90x | 56.2% |

A case with cost cuts has the same price and equity as its baseline case, because the price is set on Baseline SDE; only its cash flow, coverage, and return improve. If a seller insists on pricing off Pro-Forma SDE, show that as a separate case and say so.

---

## 3. Stage 7 - Model Outputs, Exhibits & Report File

### 3.1 JSON Input Contract for `aventure research report model`

Write a strict JSON payload (singular collection keys throughout) matching the deterministic model contract to `diligence-input.json`:

```json
{
  "businessName": "Ironworks Fitness Studio LLC",
  "asOfDate": "2026-12-10",
  "industry": "Boutique Fitness / Health & Wellness",
  "headquarters": "Austin, TX, US",
  "currency": "USD",
  "netIncomeSource": "reconstructed",
  "dataroomDocument": [
    {
      "name": "Chase Operating Checking Statements (24 Months)",
      "category": "Bank statements",
      "periodCovered": "2024-12 to 2026-11",
      "status": "complete",
      "sourceRef": "01_Bank_Statements/"
    }
  ],
  "transaction": [
    {
      "period": "2026-11",
      "amount": 41375,
      "classification": "operating_revenue",
      "vendor": "Stripe / Mindbody Gross",
      "sourceRef": "Chase_2026-11.pdf"
    },
    {
      "period": "2026-11",
      "amount": -9000,
      "classification": "rent",
      "vendor": "Oakridge Commercial LLC",
      "sourceRef": "Chase_2026-11.pdf"
    },
    {
      "period": "2026-11",
      "amount": -12233,
      "classification": "payroll",
      "vendor": "Gusto + Sub-Coaches",
      "sourceRef": "Chase_2026-11.pdf"
    }
  ],
  "providedLine": [
    { "period": "2026-11", "category": "revenue", "amountUsd": 41550, "sourceRef": "QB_PnL.xlsx" },
    { "period": "2026-11", "category": "rent", "amountUsd": 9000, "sourceRef": "QB_PnL.xlsx" },
    { "period": "2026-11", "category": "payroll", "amountUsd": 11600, "sourceRef": "QB_PnL.xlsx" }
  ],
  "tier": [
    {
      "tierName": "Unlimited Monthly",
      "activeMemberCount": 145,
      "monthlyListPriceUsd": 189,
      "discountPct": 0.03,
      "periodCount": 12,
      "sourceRef": "Mindbody_Active_Roster.csv"
    }
  ],
  "ancillaryStream": [
    {
      "streamName": "Personal Training & Retail",
      "unitCount": 61,
      "unitPriceUsd": 101.23,
      "periodCount": 12,
      "sourceRef": "POS_Ancillary_Log.csv"
    }
  ],
  "coach": [
    {
      "name": "Owner Operator",
      "role": "Lead Coach",
      "workerType": "owner",
      "payBasis": "per_class",
      "rateUsd": 0,
      "unitsPerWeek": 10,
      "weeksPerYear": 52,
      "ownerReplacementRateUsd": 45,
      "ownerReplacementTaxBurdenPct": 0.12,
      "sourceRef": "Class_Schedule_2026.xlsx"
    }
  ],
  "proFormaCut": [
    {
      "label": "Eliminate outside accountant",
      "annualSavingsUsd": 4000,
      "category": "accounting_professional",
      "confidence": "high",
      "sourceRef": "CPA_Invoices_2026.pdf",
      "note": "Move monthly bookkeeping in-house post-close"
    },
    {
      "label": "Consolidate redundant SaaS & card processing",
      "annualSavingsUsd": 5400,
      "category": "software_saas",
      "confidence": "medium",
      "sourceRef": "Vendor_Invoices.pdf"
    }
  ],
  "financing": {
    "sbaLoanPct": 0.8,
    "sbaInterestRate": 0.105,
    "sbaTermYears": 10,
    "sellerNotePct": 0.1,
    "sellerNoteRate": 0.07,
    "sellerNoteTermYears": 5,
    "sellerNoteStandbyYears": 0,
    "closingCostPct": 0.035,
    "workingCapitalUsd": 25000,
    "holdYears": 5,
    "annualSdeGrowthRate": 0.0,
    "annualCapexUsd": 5000,
    "effectiveTaxRate": 0.0,
    "exitMultipleMatchesEntry": true,
    "dscrCovenantMin": 1.25,
    "entryMultiple": [2.5, 3.0, 3.5, 4.0],
    "earningsBasis": ["T24M", "T12M"]
  }
}
```

`netIncomeSource` chooses where net income comes from: `reconstructed` (bank transactions) or `provided` (the seller's P&L lines). Leave it out to use bank transactions when they cover any of the trailing twelve months. The command refuses a source with no record in those months.

How the model counts months and what it refuses:

- **Windows are calendar months.** T12M is the twelve calendar months ending at the latest period in the input, and T24M the twenty-four. A month with no record from either source shortens the window; the figures are annualized from the months present and the report names a month missing inside the records. A window never starts before the first record: with records from February to December, T12M is those eleven months, and the report says it holds 11 of twelve.
- **Each source is annualized on its own months.** A seller statement that covers nine of the twelve months is scaled from nine, and the report says so. Enter a statement that exists only as annual totals as twelve equal monthly lines; one line holding a whole year would be read as a single month.
- **A source with no record in the window is absent.** A seller statement for an earlier year is not compared with this year's bank records.
- **The comparison covers the months both sources hold a record in, at an annual rate.** The profit-and-loss table, its title, the count of differing lines, and the first-page revenue point use that shared span, and the table's subtitle says how many months both cover when that is fewer than either source's own. `comparedCategoryVariance` holds those rows; `categoryVariance` and `annualizedCategoryVariance` hold each source over its own months, and their `varianceUsd` is a number only when both sources cover the same months, otherwise `null`. A month only one source covers has `null` variance in the monthly rows. When the two share no month, `comparedCategoryVariance` is empty and the report prints both sets of figures with no difference column and says no line is reconciled.
- **Limits the input check enforces.** `asOfDate` is a real `YYYY-MM-DD` date; `currency`, when given, is `USD`; `entryMultiple` holds at most 16 distinct values from 0.1 to 100, and a fixed `exitMultiple` lies in the same range; `earningsBasis` values are distinct, and `T24M` is calculated only when the net-income source holds a record in the twelve months before the trailing twelve (asked for alone without one, the command refuses); loan terms are at most 40 years and the hold at most 30; with a seller note, `sellerNoteStandbyYears` is shorter than `sellerNoteTermYears`.
- **A tier's or stream's `periodCount` is the months of the trailing twelve it was billed, a whole number from 1 to 12.** Leave it out for a full year. The build is set against trailing-twelve-month bank revenue, which is annualized when bank records cover fewer months, so a tier sold for six months counts six.
- **Each output is its own file.** The command refuses two flags that name one existing file, by path, symlink, or hard link (the input, each output, `--to-file`, and the readable view `--to-file` writes beside its summary), before it writes anything, and checks the input as the filesystem resolves it. It cannot detect two new output names that differ only in letter case on a case-insensitive disk, so give each output a distinct name. It has no spreadsheet output; `--out-json` holds every number.
- **What the model leaves out.** Selling costs and loan payoff charges at the sale, tax losses carried from one year to the next, and seasonality within a year: debt coverage is measured on each year's total. Where one of them applies to the deal, state its effect in the report.

Include all 12-24 monthly periods (`YYYY-MM`) in `transaction` (inflows positive, outflows negative; accepted classifications: `operating_revenue`, `cogs`, `payroll`, `rent`, `marketing`, `software`, `professional_fees`, `other_opex`, `tax`, plus non-operating `owner_draw`, `owner_contribution`, `transfer`, `debt_service`, `capex`) and `providedLine` (positive amounts by `revenue`, `cogs`, `payroll`, `rent`, `marketing`, `software`, `professional_fees`, `other_opex`, `tax`, or `net_income`). Attach verified owner adjustments via the optional root addBack array (each item carrying `label`, `annualAmountUsd`, `category` in `owner_comp` / `discretionary_personal` / `non_recurring` / `depreciation_amortization` / `interest` / `tax`, `verification` in `verified` / `partial` / `unverified`, optional `includedRatio`, `sourceRef`, and `note`), and record paused memberships on each `tier` item via its optional freezeCount and freezeMonthlyFeeUsd fields.

### 3.2 Output Files and Exhibits

| Output | Holds |
|---|---|
| `--out-json diligence-model.json` | The evaluation: every computed number (reconstructed P&L, variances, revenue build, SDE bridges, financing cases, sensitivity cells). |
| `--out-md report.md` | A complete report file in the contract of `company-research-report/references/tables-and-visuals.md`: an opening `report` block (a verdict that states the model's result, up to five key points, up to four headline figures), sections whose text cites each exhibit, the exhibits as fenced `exhibit` blocks, and a `## Sources` list of the data room documents. |
| `--pdf report.pdf` | The PDF printed from that same file. |

The exhibits the model writes into `report.md`. Each is cited in its section's text as `{exhibit:<id>}`, except the documents table, which closes the report under its own heading:

1. **Monthly revenue (`LINE`)** - one line per source with at least two months of revenue. The chart is left out when the leading source (bank records when present, otherwise the seller's statement) has fewer than two months or no revenue in any month. Its title compares the trailing twelve months with the twelve before them only when the leading source holds all twenty-four consecutive months ending at the latest month and the earlier twelve months' revenue is positive, and otherwise gives the monthly range. A note names any month inside a source's span with no record, because the line runs straight across it.
2. **Profit and loss by line (table)** - each line from both sources with bank less seller, signed, in dollars and percent. The title names the line that differs most.
3. **Bank activity left out of operating earnings (table)** - owner draws, owner contributions, transfers, debt service, and capital spending.
4. **Revenue build and staff schedule (tables)** - each tier and stream with its volume, price, months counted, and revenue; staff by pay rate and annual volume with loaded cost. Each title states its total.
5. **Owner-earnings bridge (`WATERFALL`)** - on the basis the report leads with, in thousands of dollars with up to two decimals (millions once a step reaches ten million): net income, add-backs credited, owner replacement labor, and Baseline SDE, then buyer cost cuts and Pro-Forma SDE. It is left out when no step moves net income, and another basis is stated in one sentence. The check verifies that the bridge sums.
6. **Add-backs and cost cuts (table)** - every claimed item with the amount claimed, the amount credited, its support, and its note when the input gives one. The title states how much of the claim is credited.
7. **Sources and uses (table)** - for the headline case: purchase price, closing costs, and working capital against the SBA loan, the seller note, and buyer equity, with matching totals.
8. **Yearly cash to the buyer (table)** - for the headline case: owner earnings, capital spending, tax, debt service, operating cash to equity, and DSCR for each year of the hold, with the sale proceeds in the last year's row. The note gives the sale's arithmetic and defines DSCR.
9. **Return grid (`MATRIX`)** - levered IRR in percent, one row per earnings case with the leading basis first and one column per entry multiple, with the headline case marked. The title states how the headline case's levered IRR moves from the lowest entry multiple to the highest when that case has a return at both ends, and otherwise states the range across the cases that have a return. Each cell is rounded once, as the case table prints it.
10. **Debt coverage (`BAR`)** - the lowest coverage across earnings cases at each entry multiple, with the lender's floor as a reference line. The title names the tightest multiple or counts the multiples below the floor, and the note names up to six cases below it. A breach never plots at or above the floor. It is left out when fewer than two entry multiples are priced.
11. **Financing cases (table)** - price, buyer equity, minimum DSCR, MOIC, and levered IRR for every case, the leading basis first.
12. **Data room documents (table)** - printed last, beside the sources: one row per document, each carrying its source number `[n]`; the `## Sources` list uses the same numbers. A bracketed number inside a file name or note prints in parentheses, so it is not read as a citation.

The headline case is the one the first page quotes: no cost cuts, the T12M basis when it earns, and the entry multiple nearest 3.0x. Every table has eight columns or fewer. What the report does with unusual inputs:

- **One earnings source.** With bank records or the seller's statement but not both in the trailing twelve months, the line table prints the one source with no difference columns, and the text names the missing one.
- **Months missing.** The text gives the months the window holds, names any month neither source covers, and says when the two sources cover different months. The comparison covers only the months both share.
- **No documents listed.** The coverage table and the sources list are left out.
- **A basis that loses money.** Its financing cases are left out, because a multiple of a loss prices nothing, and the text says so. With no basis earning, the financing section is left out.
- **Debt with no payment due in the hold.** A seller note on standby past the hold has no coverage ratio: the coverage chart is left out and the text says the balance falls due at the sale, and by how much the sale falls short when it does. With no debt at all, the text says no coverage floor applies.
- **A return the model cannot compute.** Its cell is blank, the first page carries no return tile, and the text says so.
- **A breach by a hair.** Coverage that rounds to the floor prints as "just under" the floor in the text, as `<1.25x` (with the floor's value) in the first-page figure, and plots a hundredth below it. Other coverage prints as the two-decimal ratio.
- **More than eight entry multiples.** The return grid prints in parts of eight columns or fewer, each titled from its own cases; the coverage chart stays one chart with a bar for each multiple.
- **An owner who works with no wage set.** The text says nothing was deducted for replacing that work, and names that owner when another owner's wage is deducted.

The command's `warnings` are the model's cautions to you: a missing pay rate, a window shorter than twelve months, owner draws to check against the add-backs. They are not printed in the report. Carry the ones that matter into the gap register in the reader's words.

A bridge, as the model writes it (totals are marked; the other points are signed changes, each the change between rounded totals so the bridge sums):

```exhibit
{
  "id": "owner-earnings-t12m",
  "title": "T12M net income of $126,800 becomes $119,400 of owner earnings after add-backs and replacement labor",
  "subtitle": "Annual amounts on the 12-month basis, in $ thousands; net income from bank records",
  "source": "Seller's data room; aVenture diligence model",
  "asOfDate": "2025-12",
  "chart": {
    "type": "WATERFALL",
    "valueFormat": "NUMBER",
    "series": [
      {
        "name": "Owner earnings",
        "point": [
          {"label":"Net income","value":126.8,"total":true},
          {"label":"Add-backs credited","value":10.8},
          {"label":"Owner replacement labor","value":-18.2},
          {"label":"Baseline SDE","value":119.4,"total":true},
          {"label":"Buyer cost cuts","value":4},
          {"label":"Pro-forma SDE","value":123.4,"total":true}
        ]
      }
    ]
  }
}
```

The coverage chart (one bar per entry multiple; `marker` draws the lender's floor, and `emphasis` names the bars the title counts):

```exhibit
{
  "id": "debt-coverage",
  "title": "Debt coverage is lowest at a 4.0x entry multiple, 1.56x against the 1.25x lender floor",
  "subtitle": "Lowest annual debt service coverage over the 5-year hold across earnings cases, in times",
  "source": "Seller's data room; aVenture diligence model",
  "asOfDate": "2025-12",
  "chart": {
    "type": "BAR",
    "valueFormat": "NUMBER",
    "series": [
      {
        "name": "Minimum debt coverage",
        "point": [
          {"label":"2.5x","value":2.49},
          {"label":"3.0x","value":2.08},
          {"label":"3.5x","value":1.78},
          {"label":"4.0x","value":1.56}
        ]
      }
    ],
    "marker": [{"label":"Lender floor","value":1.25}],
    "emphasis": ["4.0x"]
  }
}
```

After the model writes `report.md`, add the judgment sections, clear the check, render, and read every page as section 5 of `company-research-report/references/tables-and-visuals.md` directs.
