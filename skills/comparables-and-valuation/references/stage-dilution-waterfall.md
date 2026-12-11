# Deterministic Fitness, Multiples, Exit Recency & Stage-Dilution Waterfall

This reference specifies the exact deterministic equations behind `comparables-and-valuation` so every client surface (TypeScript calculator, ChatGPT code execution, or structured tables) produces identical, auditable numbers.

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
   Use weighted harmonic mean as the primary valuation multiple because `EV/Revenue` is a ratio whose denominator (revenue) should weight the aggregate cleanly without letting one high-multiple outlier skew the implied valuation.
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

## 4. Four-Rung Private Valuation Waterfall & Stage-Dilution Plug-In Slot

Resolve each private peer in strict top-down priority order and tag the winning rung as `valuationBasis`:

| Priority | `valuationBasis` | Formula | Required Inputs |
|---|---|---|---|
| 1 | `REPORTED_EV` | `reportedEvUsd` | Disclosed enterprise value or verified secondary mark `> 0` |
| 2 | `LAST_ROUND_POST_MONEY` | `lastRoundPostMoneyUsd` | Disclosed priced-round post-money valuation `> 0` |
| 3 | `STAGE_DILUTION_INFERRED` | `lastRoundAmountUsd / stageDilution[stage]` | Disclosed latest round size `> 0` and mapped `fundingStage` |
| 4 | `REVENUE_MULTIPLE_INFERRED` | `revenueUsd * benchmarkEvToRevenue` | Dated revenue `> 0` and active weighted harmonic `EV/Revenue` `> 0` |
| - | `UNAVAILABLE` | `null` | None of Rungs 1-4 available (report under Gaps) |

### Pluggable Stage-Based Equity-Issuance Dilution Slot

Rung 3 (`STAGE_DILUTION_INFERRED`) isolates stage dilution behind a single replaceable table so a dedicated stage-based equity-issuance dilution skill or dataset can drop in without modifying any other waterfall rung:

| Stage Key | Default Median Equity Dilution Sold | Implied Post-Money Multiplier (`1 / dilution`) |
|---|---|---|
| `preSeed` | `0.15` (15%) | `6.67x` round size |
| `seed` | `0.20` (20%) | `5.00x` round size |
| `seriesA` | `0.20` (20%) | `5.00x` round size |
| `seriesB` | `0.17` (17%) | `5.88x` round size |
| `seriesC` | `0.14` (14%) | `7.14x` round size |
| `growth` | `0.10` (10%) | `10.00x` round size |

**Plug-in override contract**:
- When a companion stage-dilution skill (or user onboarding preference) provides stage-specific, sector-adjusted, or vintage-adjusted equity-issuance dilution fractions in `(0, 1]`, substitute those values into the stage table before running Rung 3 and note the override source in Sources & Gaps.
- If the user disables stage-dilution fallback in onboarding, skip Rung 3 and fall directly from `LAST_ROUND_POST_MONEY` to `REVENUE_MULTIPLE_INFERRED`.
- Compute the fitness-weighted category average private valuation using only active peers with a non-null `impliedValuationUsd`, reporting both the count of valued peers and the breakdown by `valuationBasis`.
