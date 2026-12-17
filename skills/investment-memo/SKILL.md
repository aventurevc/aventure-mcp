---
name: investment-memo
description: "Use only when asked for an investment memo: a falsifiable investment thesis on a private or public company, its data audit, valuation and return framing, a bear-case red-team, and decision-ready tables. For a general company research report, use company-research-report."
metadata:
  title: Investment Memo
---

# Investment Memo

The deliverable is an investment committee memorandum on a private startup, growth equity candidate, small-business acquisition, or public equity. It uses the same Markdown report file, archetypes, evidence tiers, and PDF rendering as `company-research-report`; it differs in having a falsifiable thesis, a what-must-be-true table, and a pre-mortem. Read `aventure` and `aventure-cookbook` first for authentication and identity. From `company-research-report`, load only `company-research-report/references/tables-and-visuals.md` (report file, exhibits, PDF rendering) and `company-research-report/references/archetypes.md` (archetype classification, evidence tiers, valuation lens).

Drive the investigation from aVenture structured JSON (`format: "json"` in MCP, `--data` in CLI) plus primary sources, and test every bullish premise against a bear case. Date the memo per `aventure-cookbook` §10 Write the Report; its page one also names the archetype and capital profile.

## 1. Thesis

The verdict is the conclusion and its main condition (`company-research-report/references/tables-and-visuals.md` §1). Write it as one causal sentence: what economic outcome the company can reach over a stated horizon, the evidenced mechanism, the binding condition, and the named rival or failure mode that breaks it. Key points add evidence the verdict does not state. "What must be true" lists each condition once; the risk section holds each condition's reversal signal and does not restate it.

## 2. Diligence Protocol

1. **Identity and capital stack audit.** Resolve via `getEntityLookup` (`format: "json"`). Pull `listEntityFundraiseRounds`, `listEntityInvestors`, `listEntityPersonAssociations`, `listEntityResearchDetails`, and `listNews`. For public issuers, call `lookupSecCompany`. Reconcile every equity round, debt facility, grant, and preference-stack overhang; track lead investor conviction and follow-on participation across rounds.
2. **Product, buyer, and economics.** What budget line pays for this? What measurable return or compliance requirement forces adoption over the status quo? Distinguish announced pilots, design partnerships, and LOIs from committed recurring or unit-margin revenue.
3. **Competitive moat.** Read stored peers per `aventure-cookbook` §6 and verify named direct rivals on their own sites. Map why incumbents cannot bundle the workflow away and quantify buyer switching costs (data migration, hardware tooling, qualification cycles, contracts).
4. **Valuation and return framing.** Use the archetype's valuation and diligence lens in `company-research-report` `references/archetypes.md`, and `comparables-and-valuation` for any valuation claim. For a large private company, compare the latest disclosed post-money valuation against public peer multiples and compute the implied revenue needed to justify a 2x-3x exit multiple; never fabricate private revenue. When underwriting an acquisition from a seller's or broker's data room, use `dataroom-financial-diligence` for the bank-reconciled quality of earnings, Baseline versus Pro-Forma SDE, and DSCR and levered IRR sensitivity tables.
5. **Bear case and pre-mortem.** Assume the investment lost 50% to 100% of capital (or trailed the index by 50% or more) over 36 months. Write the three most probable failure paths, each with its exact observable trigger.

## 3. Deliverable Outline

1. IC verdict and up to four headline figures.
2. Thesis and What Must Be True: a table of three to five falsifiable conditions, each with its evidence and basis.
3. Business model, offering economics, and moat durability.
4. Capitalization history, investor quality, and governance table.
5. Competitive benchmarking and substitute pressure table.
6. Bear case pre-mortem and thesis-reversal triggers: one table, each trigger tied to a condition from item 2 and stated here only.
7. Diligence checklist and unresolved data gaps: the next five primary questions for management or founders.
8. Sources, in the report contract's source list.

## 4. Evidence and Writing

Apply `aventure-cookbook` §11 Evidence Rules. Write the memo under `aventure-cookbook` §10 Write the Report.
