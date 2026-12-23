---
name: onboarding
description: "First-run setup for the aVenture plugin: captures the investor lens and default reporting currency in one structured turn. Use when the user asks to set or change their aVenture analysis preferences."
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

Use structured form elicitation when the host client supports it; otherwise present one compact message listing the two choices with defaults highlighted so the user can accept both defaults with a single `"defaults"` reply or override either:

1. **Investor lens**
   - `VC / Growth Equity` *(default)*: prioritizes `EV/Revenue`, YoY growth, and private peer fitness.
   - `M&A / PE Buyout`: prioritizes `EV/EBITDA`, cash-flow and SDE quality of earnings, and precedent M&A exit multiples.
2. **Default reporting currency**
   - `USD` *(default)*, `EUR`, `GBP`, or any ISO 4217 code. Every figure stays labeled with currency and as-of date.

## Confirmation & Handoff

1. Echo only the values the user changed, in one line (for example: `Lens: M&A / PE Buyout | Currency: EUR`); with no change, say the defaults apply.
2. Keep the lens and currency for the session, until the user changes them. Never pass either as a tool argument: no tool takes them as a top-level setting. The lens decides which multiples and evidence `comparables-and-valuation` leads with, in the analytical skills (`comparables-and-valuation`, `company-research-report`, `competitive-landscape`, `investment-memo`, `dataroom-financial-diligence`) loaded through `aventure_help`. The currency is the presentation currency for converted figures in what you write after `research_company`, `aventure_workspace`, `open_research_workspace`, or `aventure_read` return, labeled with the conversion date.
3. Ask for the first target company, URL, or sector to analyze, or proceed immediately if the user already named one.
