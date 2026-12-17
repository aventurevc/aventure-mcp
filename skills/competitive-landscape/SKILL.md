---
name: competitive-landscape
description: "Use only when asked for a competitive landscape report on a company, product, or investment firm: the field within a stated boundary, player classes, the axes buyers trade off, a sourced player table, recent funding and M&A, unmet needs, and the subject's position."
metadata:
  title: Competitive landscape
---

# Competitive Landscape

The deliverable maps the field within a stated boundary, so a reader sees who else wins the same buyers, how the field is moving, and where the subject stands. A competitor analysis goes deep on a few rivals; this report goes wide.

## Inputs

- The subject: an aVenture URL or a name. The URL wins when both appear.
- Segment or region (optional): it is the landscape's boundary.
- Context (optional): the reader's purpose, period, or players of interest.

Apply the optional inputs and the context through every step; the defaults below apply only where they are absent. Facts the user supplies are claims to verify.

Before any lookup, apply the storage check in `aventure-cookbook` §6. Apply Analyze Business Implications (§9) and comparative benchmarking matrix discipline from `company-research-report` (`references/tables-and-visuals.md`) within this framework, keeping this report's evidence and output rules.

## 1. Pin the Subject

1. Use available aVenture reads first (`format: "json"` in MCP, `--data` in CLI): the subject's record holds its description, headquarters, founding year, funding rounds, people, news, and research. With the aVenture MCP server or CLI, an aventure.vc URL resolves in one read (`getEntityLookup`); the `aventure` skill names the other reads. Make these reads before any web search. Without an aVenture tool, follow Surfaces and Setup: connect CLI/MCP/API and sign in (`aventure` §1 step 2). When no matched record results, establish identity from the subject's own site and filings, say so in the report, and never invent record contents.
2. Name the exact entity the report covers, as of today. Brands, legal entities, parents, subsidiaries, and spin-offs are different subjects, and ownership changes. Map the landscape of the unit that sells to the buyer, under its current owner.
3. When two records fit the name, stop and report both candidates with the fact that separates them.

## 2. Set the Boundary

State in one sentence: the buyer, the job they pay for, and the geography. Every player in the report sells to that buyer for that job, or is a named substitute for it.

An investment firm competes in two markets: for deals (founders choosing among investors) and for capital (limited partners choosing among funds). A fund subject competes as its own vehicle: its vintage, size, and mandate set its peers. Say which market the report covers, or cover both in separate sections, comparing mandate, stage, check size, deployment pace, access, terms, fundraising, and disclosed fund performance with matching basis, instead of product and pricing.

## 3. Find the Players

1. For offering-level competition, use `competitor-analysis` §2 step 1 to verify offerings and discover direct rivals. Apply this report's broader coverage rule in step 4 rather than the competitor analysis shortlist. For a fund or investment firm, find peers within the fund or firm market defined in §2.
2. Verify each candidate against the boundary from its own site or documentation. A similar description does not prove the same buyer.
3. Sort players into classes: incumbents, funded challengers, adjacent platforms that bundle the capability, open-source or in-house alternatives, and substitutes that do the job another way.
4. State the materiality rule before selecting (for example, a minimum scale, presence in buyer shortlists, or recent funding). In a fragmented field, cover each class with its most material players and say the set is representative; claim exhaustiveness only when the evidence shows it. Name the excluded near-boundary players with the reason.

## 4. Analyze

- Positioning axes: the two dimensions buyers trade off in this segment (for example price against depth of integration, or self-serve against enterprise sales), justified with buyer evidence, with each player placed on them.
- Player table: name, founded, headquarters, scale signal (revenue, customers, headcount, or total funding, each with its date), target buyer, pricing model, and the capability that distinguishes it.
- Movement in the last 24 months, or the requested period: funding rounds with amounts and leads, acquisitions with announcement and completion dates, shutdowns, launches, and price changes.
- Structure: assess concentration only from market shares with a stated, matching denominator; otherwise describe the observed structure and say that shares are unknown.
- Unmet needs: before calling a need open, name the alternatives and workarounds buyers use today, the evidence that the need is unmet, and any evidence buyers would pay to solve it.
- The subject's position: its class, its place on the axes, and the players closest to it.

## 5. Write the Report

Date the report as `aventure-cookbook` §10 directs. Then:

1. Answer: three to five sentences on the field's shape and the subject's place in it.
2. Boundary, player classes, and coverage.
3. Player table.
4. Positioning on the two axes.
5. Funding, M&A, launches, and exits in the period.
6. Unmet needs and the subject's position.
7. Gaps: what could not be established.

## Evidence Rules
- Apply `aventure-cookbook` §11 Evidence Rules.

## Writing Rules
- Write the report under `aventure-cookbook` §10 Write the Report.
- Describe a player by what it sells and to whom. Name the measure behind "crowded space", "rapidly evolving landscape", and "key players", or leave them out.
