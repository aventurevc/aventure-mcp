# Deterministic Fitness, Multiples, Exit Recency & Stage-Dilution Waterfall

This reference describes fitness weighting, multiples, exit recency, and the evidence needed to compare private valuation bases. The venture-round model owns round calculations; these methods do not claim workbook parity.

## 1. Four-Factor Fitness Scoring

Each comparable candidate is scored on four bounded factors in `[0, 1]`:

| Factor | Default Weight | Scoring Basis |
|---|---|---|
| `productOverlap` | `0.35` | Direct overlap in core capabilities, technical architecture, and buyer workflow |
| `buyerOverlap` | `0.30` | Same economic buyer persona, company size tier, and industry vertical |
| `gtmOverlap` | `0.20` | Matching distribution motion (PLG self-serve, inside sales, enterprise field, channel) |
| `scaleProximity` | `0.15` | Proximity in ARR/revenue, headcount, or enterprise scale band |

Raw fitness score for candidate `i` with weights `W = (w_p, w_b, w_g, w_s)` where `sum(W) > 0`:

```text
fitness_i = (w_p * productOverlap_i + w_b * buyerOverlap_i + w_g * gtmOverlap_i + w_s * scaleProximity_i) / (w_p + w_b + w_g + w_s)
```

Across active included comparables `A` (`included = true`), normalized weights sum to `1`:

```text
normWeight_i = fitness_i / sum_{j in A}(fitness_j)
```

If every active comparable has `fitness_j = 0`, assign uniform weights `1 / |A|`. Excluded peers (`included = false`) receive `normWeight_i = 0` and do not enter any multiple or market-size calculation.

## 2. Weighted Public Multiples

For any metric series `x_i` over active included comparables with normalized weights `w_i`:

- **Positive-only valuation multiples (`EV/Revenue`, `EV/EBITDA`)**: exclude observations where `x_i` is missing, non-finite, or `<= 0` (for example, negative EBITDA makes `EV/EBITDA` non-meaningful). Track `includedCount` and `excludedCount` explicitly.
- **Growth metrics (`YoY Revenue Growth`)**: include all finite values (including zero or negative growth) in `includedCount`, weighted arithmetic mean, and weighted median; skip `x_i <= 0` when computing the weighted harmonic mean so division by zero or sign inversion never occurs.

Let `S` be the included subset and `W_S = sum_{i in S}(w_i)`:

1. **Weighted Harmonic Mean** (over `S+ = { i in S : x_i > 0 }`, `W_pos = sum_{i in S+}(w_i)`):
   ```text
   harmonicMean = W_pos / sum_{i in S+}(w_i / x_i)
   ```
   Lead with the fitness-weighted harmonic mean as a conservative descriptive benchmark alongside the arithmetic mean and median. Fitness weights express comparable similarity, not revenue weights; this statistic is not aggregate enterprise value divided by aggregate revenue and does not eliminate outlier effects. Publish one scoring table in the report with each peer's factor scores, the factor weights, any exit recency weight, and the normalized weight each metric used, and point every weighted result to it.
2. **Weighted Arithmetic Mean**:
   ```text
   arithmeticMean = sum_{i in S}(w_i * x_i) / W_S
   ```
3. **Weighted Median**: sort `S` ascending by `x_i` and accumulate weight `cumW`. Return the first `x_k` where `cumW >= W_S / 2`; if `cumW == W_S / 2` exactly, return `(x_k + x_{k+1}) / 2`.

## 3. Precedent Exits: 3-Year -> 5-Year Recency Window

Compute deal age in years relative to `asOfDate`:

| Age Band (`ageYears`) | Recency Multiplier (`recencyWeight`) | Window Inclusion |
|---|---|---|
| `0 <= age <= 1` | `1.00` | Included in `3y` and `5y` |
| `1 < age <= 2` | `0.75` | Included in `3y` and `5y` |
| `2 < age <= 3` | `0.55` | Included in `3y` and `5y` |
| `3 < age <= 5` | `0.30` | Included ONLY in `5y` fallback |
| `age > 5` | `0.00` (excluded) | Out of window |

**Auto-expansion rule**: count usable included exits within `<= 3` years (exits with a positive disclosed exit EV or positive exit `EV/Revenue`).
- If `threeYearUsableCount >= 5` (default `minThreeYearExitCount`), lock `windowYearsUsed = 3`.
- If `threeYearUsableCount < 5`, auto-expand to `windowYearsUsed = 5` and include `3 < age <= 5` deals at `0.30` recency weight.

**Combined exit weight**:

```text
rawExitWeight_i = fitness_i * recencyWeight_i
```

Normalize `rawExitWeight_i` across active in-window exits to compute weighted average exit EV and weighted exit `EV/Revenue` (harmonic, arithmetic, and median).

## 4. Private valuation evidence and round estimates

Keep each observation's date, currency, source, and basis. Disclosed enterprise value and revenue-multiple-inferred enterprise value are EV; priced-round post-money and secondary marks are equity observations; SAFE caps are financing terms, not post-money equity valuations. Compare and aggregate only like bases. Convert EV to equity only when the relevant dated debt, cash, and other adjustments are sourced; disclose the bridge. An unspecified reported valuation stays ambiguous, with both interpretations where supported.

For a priced-round calculation, independently verify the financing date, instrument, stage, geography, currency and primary equity proceeds; use whole original currency units. If primary proceeds are not disclosed, derive them only when the sources reconcile the full financing package and prove the residual is new cash paid for the priced equity tranche. Subtract debt, secondary sales, SAFEs, grants, and any other proceeds outside that tranche. Use an ownership fraction bought by that same cash. A gross amount, a partial breakdown, or terms that cross tranches do not establish primary proceeds. Preserve disclosed pre-money, post-money, equity sold, and complex terms; do not bridge unreliable terms. Unknown facts remain unknown.

Use the venture-round model for ownership calculations and supported screening estimates. For primary proceeds `P` and a verified fraction `s` of post-money equity sold, `post-money = P / s` and `pre-money = post-money - P`. When using an eligible benchmark instead, `P50 post-money = P / adjusted dilution`; subtract `P` from each post-money scenario to derive its pre-money counterpart. For an EV estimate from a suitable comparable multiple, `EV = dated revenue × EV/Revenue`. A multiple or a SAFE cap alone is not a company valuation.

The round model uses only medians published by the financing date, within the supported vintage and stage/size range. It selects an eligible geography and sector cohort and weights each vintage with an exponential half-life. U.S. and Bay Area coverage does not justify assuming a missing geography or extrapolating to other markets. For non-USD benchmark estimates provide a sourced USD-per-unit rate dated no later than the round and within seven days. Report the selected cohort, source vintages, P50 and uncertainty, and identify screening assumptions as unvalidated transaction-level coverage. If inputs or eligible benchmarks are missing, report the gap rather than inventing a stage median. SAFE caps remain separate even when a supported SAFE screening estimate is available.
