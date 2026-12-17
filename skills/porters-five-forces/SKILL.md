---
name: porters-five-forces
description: "Use only when asked for a Porter's Five Forces analysis of the industry a company or product competes in: a defined industry boundary, each force rated from structural evidence, its direction, the profit implication, and the subject's position."
metadata:
  title: Porter's Five Forces
---

# Porter's Five Forces

The deliverable explains how much profit the industry's structure allows and who captures it. It rates each force from structural evidence, states where each force is heading when evidence shows it, and places the subject within that structure.

## Inputs

- The subject: an aVenture URL or a name. The URL wins when both appear.
- Industry boundary (optional): analyze exactly that product and geography.
- Context (optional): the reader's purpose or time horizon.

Apply the optional inputs and the context through every step; the defaults below apply only where they are absent. Facts the user supplies are claims to verify.

Before research, load the `aventure-cookbook` skill and apply Analyze Business Implications (`aventure-cookbook` §9) plus structured `force` scorecard output from `company-research-report` (`references/tables-and-visuals.md`) within this framework. Keep this report's evidence and output rules.

## 1. Pin the Subject

1. Use available aVenture reads first (`format: "json"` in MCP, `--data` in CLI): the subject's record holds its description, headquarters, founding year, funding rounds, people, news, and research. A Five Forces entry already in the record is a hypothesis to verify and date. With the aVenture MCP server or CLI, an aventure.vc URL resolves in one read (`getEntityLookup`); the `aventure` skill names the other reads. Make these reads before any web search. Without an aVenture tool, follow Surfaces and Setup: connect CLI/MCP/API and sign in (`aventure` §1 step 2). When no matched record results, establish identity from the subject's own site and filings, say so in the report, and never invent record contents.
2. Name the exact entity the report covers, as of today. Brands, legal entities, parents, subsidiaries, and spin-offs are different subjects, and ownership changes. Name the unit under its current owner; units can differ in product and geographic scope. Establish each unit's buyers, suppliers, and rivals from evidence, under its current owner.
3. When two records fit the name, stop and report both candidates with the fact that separates them.

## 2. Define the Industry

State the boundary in one sentence: the product, the buyer, and the geography. Too broad ("software") hides the forces; too narrow ("the subject's niche feature") drops real rivals and substitutes. When the subject operates in industries with different structures, analyze each economically material one separately, or analyze one and limit every conclusion to it; never present one industry's structure as the whole company's.

## 3. Rate Each Force

Rate each force low, medium, high, or unrated. High means stronger pressure on the profits of the industry's incumbents. Explain how the decisive drivers set the rating and how conflicting evidence was resolved; do not count drivers. A force with no evidence is unrated.

| Force | Structural drivers to test |
|---|---|
| Rivalry among existing competitors | Number and size balance of rivals (concentration from market shares with a stated denominator), industry growth rate, fixed-cost share, product differentiation, switching costs, exit barriers, price-cutting history |
| Threat of new entrants | Capital required, scale economies, network effects, proprietary technology or data, regulatory licenses, access to distribution, incumbent retaliation history, recent entries and their outcomes |
| Bargaining power of suppliers | Supplier concentration relative to the industry, supplier dependence on this industry, uniqueness of inputs, switching costs, supplier forward integration |
| Bargaining power of buyers | Buyer concentration and purchase volume, price sensitivity, switching costs, buyer backward integration, information available to buyers |
| Threat of substitutes | Alternatives that do the same job another way, their price-performance relative to the industry, buyer switching cost to them |

Assess distinct supplier groups and buyer segments separately when they differ. An input's share of industry cost measures exposure, not bargaining power on its own.

For each force, state its direction over the requested horizon (default two to three years) as strengthening, stable, weakening, or unknown. A direction is an inference: give its mechanism and the evidence behind it.

Regulation, complementary products, and technology shifts are not forces; describe each through the force it moves.

## 4. Draw the Implication

1. Industry profitability: prefer multi-year returns on invested capital for comparable businesses; operating margins are a proxy, labeled as one. Compare only against a named benchmark (public peers' filings, or a published dataset such as Aswath Damodaran's industry margin and return tables), and separate the industry's structure from one company's position and from temporary conditions.
2. Who captures value: industry participants, suppliers, or buyers.
3. The subject's position: which forces bear on it hardest and whether its strategy (cost, differentiation, focus) defends against them, with evidence.

## 5. Write the Report

Date the report as `aventure-cookbook` §10 directs. Then:

1. Answer: three to five sentences on the industry's structural attractiveness and the subject's position in it.
2. Industry boundary.
3. One section per force: rating, decisive drivers with evidence, direction.
4. A table of the five ratings and directions.
5. Profit implication and the subject's position.
6. What would change this view: the measurable shifts that would move a rating.
7. Gaps: what could not be established.

## Evidence Rules
- Apply `aventure-cookbook` §11 Evidence Rules.
- Show calculation inputs for every share and concentration figure.
- Keep announcement and completion dates apart: an announced merger has not yet changed concentration.

## Writing Rules
- Write the report under `aventure-cookbook` §10 Write the Report.
- Give "intense competition" its measure, and name the barriers behind "high barriers to entry".
- The ratings table carries the five ratings and directions; the force sections add the drivers and evidence behind them.
