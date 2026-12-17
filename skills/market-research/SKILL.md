---
name: market-research
description: "Use only when asked for a market research report on the market a company or product sells into: market boundary, size with shown arithmetic, growth, segments, buyers, pricing, regulation, and the subject's position."
metadata:
  title: Market research
---

# Market Research

The deliverable lets an investor or operator decide whether the subject's market is large, growing, and reachable enough to matter. Every conclusion traces to evidence.

## Inputs

- The subject: an aVenture URL or a name. The URL wins when both appear.
- Market or segment (optional): it fixes the market boundary; analyze that boundary even when the subject also sells elsewhere, and say so.
- Context (optional): the reader's geography, period, or decision.

Apply the optional inputs and the context through every step; the defaults below apply only where they are absent.

Before research, load the `aventure-cookbook` skill and apply Analyze Business Implications (`aventure-cookbook` §9) alongside evidence-tier verification from `company-research-report` (`references/reasoning-and-red-team.md`) within this framework.

## 1. Pin the Subject

1. Resolve the subject per `aventure-cookbook` §1 and make the aVenture reads (`format: "json"` in MCP, `--data` in CLI) before any web search: the record holds its description, headquarters, founding year, funding rounds, people, news, and research. Without an aVenture tool, follow Surfaces and Setup (`aventure` §1 step 2).
2. Name the exact entity the report covers, as of today, following the subject rules in `aventure-cookbook` §1: brands, legal entities, parents, subsidiaries, and spin-offs are different subjects, so verify current ownership and reporting scope before using any figure.
3. A product subject is analyzed in its own market; its provider is context. For a whole sector, theme, or set of companies rather than one subject's market, use `sector-research-report`.

## 2. Define the Market

State the boundary in one sentence before sizing anything: the buyer, the job the buyer pays to get done, the product category, and the geography. A boundary taken from the subject's marketing copy ("the AI-native workflow market") is restated as buyers and budgets.

## 3. Size It

Load the market-sizing skill and apply its Inputs defaults (horizon and currency, unless the request names them) and its Read What aVenture Already Holds through Derived Values and Growth (market-sizing Steps 2–13) to the Define the Market (§2) boundary: its boundary cards, input ledger, build-up, break-down, floor, reconciliation, SAM, SOM, ranges, and growth. Reuse its tables in Write the Report (§5) item 3 instead of restating them, keep this report's evidence and output rules, and do not write that skill's report.

## 4. Analyze

- Segments: split the market along the axis buyers choose on (company size, use case, channel, region), with each segment's size or share where a source measures it.
- Demand drivers and constraints: each names its mechanism and its evidence (a regulation date, a price change, a measured adoption rate). A driver without evidence is cut.
- Buyers: who signs, from which budget line, through what purchase process, with what switching cost.
- Pricing: published price points and models across the main sellers; note where prices are not public.
- Regulation: rules in force or scheduled that change demand or cost, with dates.
- The subject's position: its rank or share against the three to five largest named vendors in the boundary, each cited, its revenue or scale where disclosed, and the segments it serves. Compute share only when numerator and denominator cover the same offering, geography, period, and revenue basis. Where no source measures a vendor's share, write "not disclosed"; never estimate a rival's share or range. The subject's own share follows implied share / modeled implied share (market-sizing Step 13 item 2), labeled "modeled implied share" when either side is an estimate.

## 5. Write the Report

Date the report per `aventure-cookbook` §10 Write the Report. Then:

1. Answer: three to five sentences on the market's size, growth, and what that means for the subject.
2. Market boundary.
3. Size and growth: the market-sizing input ledger, build-up tree, summary, reconciliation, SAM, and SOM tables, each estimate with its method, period, and source; a figure computed from these tables cites the table.
4. Segments, buyers, pricing, drivers and constraints, regulation.
5. The subject's position.
6. What would change this view: the two or three measurable signals that would move the conclusion.
7. Gaps: each figure the report needed and could not establish.

With a shell, write the report as the Markdown report file in the `company-research-report` skill, `references/tables-and-visuals.md`, checked and rendered to PDF with `aventure research report pdf`: the sizing tables become titled exhibits, and a figure computed from one cites that exhibit and carries `[Derived]`. Without a shell, follow that skill's no-shell hand-off.

## Evidence Rules

Apply `aventure-cookbook` §11 Evidence Rules. Also: never estimate a rival's share or a private company's revenue without labeling the method; cite a figure computed from the market-sizing tables to that table instead of a page.

## Writing Rules

Write the report under `aventure-cookbook` §10 Write the Report. Domain rule: a figure that cites a market-sizing table names that table.
