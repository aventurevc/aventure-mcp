---
name: onboarding
description: "First-run onboarding skill for the aVenture ChatGPT Plugin (extensions.com.openai.onboardingSkill): captures investor lens, default currency, public-comp and 3-to-5-year exit toggles, and stage-dilution fallback preferences in one structured turn."
metadata:
  title: Onboarding
---

# aVenture Onboarding

Capture the user's default analytical preferences on first run (or when asked to change defaults) in **one structured turn**, then move immediately into their research request. Never stall behind multi-turn setup interviews.

## When to Run

- Automatically on first plugin session via `extensions.com.openai.onboardingSkill`.
- Explicitly whenever the user asks to configure or update their aVenture analysis preferences.
- If the user's opening message already asks a direct company, funding, or comparables question, answer or begin that task using defaults and offer the one-turn preference check inline rather than blocking the answer.

## One-Turn Preference Capture

Use structured form elicitation when the host client supports it; otherwise present one compact message listing the four choices with defaults highlighted so the user can accept all defaults with a single `"defaults"` reply or override specific items:

1. **Investor lens**
   - `VC / Growth Equity` *(default)* — prioritizes `EV/Revenue`, YoY growth, private peer fitness, and stage-dilution valuation inference.
   - `M&A / PE Buyout` — prioritizes `EV/EBITDA`, cash-flow / SDE quality of earnings, and precedent M&A exit multiples.
2. **Default reporting currency**
   - `USD` *(default)*, `EUR`, `GBP`, or any ISO 4217 code (all figures remain labeled with currency and as-of date).
3. **Comparables & exit scope toggles**
   - Public comparables: `On` *(default)* / `Off`
   - Precedent exits (`3y` window, auto-expanding to `5y` only when fewer than 5 usable exits exist): `On` *(default)* / `Off`
4. **Private valuation stage-dilution fallback**
   - `Default stage-median dilution table` *(default)* — infers undisclosed post-money valuations from latest round size when reported EV and post-money are absent (`comparables-and-valuation`).
   - `Revenue-multiple only` — skips stage-dilution inference and falls directly to weighted `EV/Revenue`.
   - `Custom stage table` — lets the user specify custom equity dilution fractions in `(0, 1]` by stage (`preSeed`, `seed`, `seriesA`, `seriesB`, `seriesC`, `growth`; convert percentages such as `20%` to `0.20`).

## Confirmation & Handoff

1. Echo the active preferences in one compact summary line (for example: `Lens: VC / Growth Equity | Currency: USD | Public Comps: On | Exits: On (3y->5y) | Stage Dilution: Default`).
2. Carry these preferences forward when you open a profile with `research_company`, compare companies with `aventure_workspace`, use `open_research_workspace` on Desktop, or run analytical skills through `aventure_read` and `aventure_help` (`comparables-and-valuation`, `company-research-report`, `competitive-landscape`, `investment-memo`, `dataroom-financial-diligence`) until the user changes them.
3. Ask for the first target company, URL, or sector to analyze — or proceed immediately if the user already named one.
