---
name: leadership-track-record
description: "Use only when asked for a track record of a founder, executive, or investor: a verified, dated role history, outcomes during each tenure with careful attribution, board seats and investments, public record matters, and unverified claims flagged. For a full single-person investment-banking diligence dossier, load person-investment-dossier."
metadata:
  title: Track record
---

# Track Record

The deliverable is a verified account of a person's professional record, so a reader deciding on a hire, a board seat, an investment, or a partnership sees what the person did, what happened while they were there, and what remains unverified. It covers professional conduct only.

## Inputs

- The subject: an aVenture person URL or a name. The URL wins when both appear.
- Role or decision it informs (optional): weight the analysis toward evidence that bears on it.
- Context (optional): facts or constraints the reader supplied.

Apply the optional inputs and the context through every step; the defaults below apply only where they are absent. Facts the user supplies are claims to verify.

For a deep single-person investment-banking diligence dossier (requiring executive scorecards, archetype-specific playbooks, adversarial governance red-teaming, dynamic analytical exhibits, and targeted off-list reference questions), load `person-investment-dossier` and its references alongside this skill. Before research, load `aventure-cookbook` and apply Analyze Business Implications (`aventure-cookbook` §9) within this framework. Keep this report's evidence and output rules.

## 1. Pin the Person

1. Use available aVenture reads first, passing `format="json"` on MCP calls (or `--data` / `--json` on CLI) so nested role, round, and investment arrays are never truncated:
   - Known `aventure.vc/people/<slug>` or external profile URL: call `getPersonLookup` (`aventure_read`), then `getPerson` (`pathParams.personId`) when an id is returned.
   - Read-only name lookup: call `searchPeople` or `searchNaturalPeople` to compare identity disambiguators before reading detail.
   - Pull full sub-resources in parallel before any web search: `getPersonGraph`, `getPersonInvestorActivity`, `listPersonEntityAssociations` (unfiltered by current status), `listPersonInvestments`, `listPersonUrls`, `listPersonAddresses`, `listPersonBlogPosts`, `listPersonRepositories`, `listPersonUniqueIds`, and `listNews` (`query: {"owner.personId": "<personId>"}`).
   - Make these reads before any web search. Without an aVenture tool, follow Surfaces and Setup: connect CLI/MCP/API and sign in (`aventure` §1 step 2). When no matched record results, establish identity from organizations' own pages and filings, say so in the report, and never invent record contents.
2. Disambiguate before collecting. Keep a source only when it matches the person's organization, role, and period, through a linked profile or an identifier where one exists. A name or a photograph alone does not establish identity.
3. When two people fit, stop and report both candidates with the fact that separates them.

## 2. Build the Role History

For each role: organization, title, start and end dates, and the source. Prefer filings, the organization's own pages, and dated announcements over self-published biographies. Mark each role confirmed (a filing, the organization's own record, or dated reporting) or self-reported (only the person's own biography or profile). An employer's announcement confirms an appointment; it does not independently confirm a claim about the person's performance. Confirm each current role, with every co-holder of a shared role, from the organization's own team page, `listEntityPersonAssociations`, or a dated announcement within the last six months; an aVenture people list is a lead until confirmed at source. Founders are named from the organization's own history or filings.

## 3. Assess Outcomes (Counterfactual Tenure Attribution)

1. For each significant role, read the organization's stored record (`getEntityLookup` / `getEntity`, `listEntityFundraiseRounds`, `listEntityInvestors`, `listEntityValuations`, `listEntityPersonAssociations` with current and historical roles) plus primary web filings (`lookupSecCompany`, `searchWeb` / `getWebSearchJob`) and collect measurable events during the verified tenure, each metric at its latest figure (a superseded figure appears only beside the current one): funding raised, revenue or customer milestones, launches, acquisitions (announcement and completion dates apart), layoffs, shutdowns, regulatory actions, and C-suite/co-founder leadership departures.
2. For material outcomes, establish the baseline the person inherited, the tenure length, the responsibilities, co-executives sharing authority, and the market or capital-cycle context. Separate inherited momentum, co-founder/team contribution, and effects that appeared after the person left. Do not invent a comparison no source supports.
3. Report company events during a tenure as tenure outcomes. Credit or blame the person only where a source documents their contribution, and say whether that source is independent or an interested party. Title and timing never establish causation.

## 4. Add Interlocks, Governance & Public Record Matters

- Board seats, advisory roles, co-investors, and angel/venture investments, from `getPersonGraph`, `listPersonInvestments`, `getPersonInvestorActivity`, and filings; test for related-party or competitive conflicts.
- Public statements, technical work (`listPersonRepositories`, patents, RFCs), and published work (`listPersonBlogPosts`) relevant to the role, dated and linked.
- Governance & insider alignment (for public companies: dual-class voting vs economic ownership, Summary Compensation Table totals, Rule 10b5-1 vs discretionary Form 4 dispositions; for private companies: tender liquidity, executive bench attrition, regulatory licensing; for closely held operating businesses: legal standing, licenses, and key-person concentration).
- Legal and regulatory matters only from court records, regulator releases, or established outlets reporting on them. For each: jurisdiction, proceeding number, the matched respondent, the latest dated disposition you verified, and any appeal. Keep proceedings against an organization apart from proceedings against the person. Label allegations as allegations.
- State the coverage of every negative search: exact registries and sources searched and read date. Finding nothing does not establish a clean record.
- Exclude personal life, family, health, home location, and anything not tied to professional conduct.

## 5. Write the Report

The report's first line is "As of YYYY-MM-DD." Then include dynamic structured Markdown tables tailored to available evidence:

1. **Answer**: three to six sentences on the person's verified record, attribution balance, governance posture, and primary gating risk as it bears on the reader's decision.
2. **Role history & tenure attribution table**: organization, title, dates, verification tier, inherited baseline vs tenure outcome, counterfactual attribution note, source.
3. **Board seats, investments & network interlocks table**: entity/vehicle, relationship, period/round, disclosed stake, strategic alignment or conflict risk, source.
4. **Governance, operating & bench stability summary**: tailored to whether the primary employer is public, large private, early-stage private, or a small operating business.
5. **Public record matters & negative-proof coverage table**: proceedings found plus exact registries searched with zero-hit dates.
6. **Unverified claims & discrepancies**: performance claims, date/title mismatches, or self-reported-only roles.
7. **Gaps & off-list reference-check probes**: what could not be established plus specific counterparty reference questions that test the remaining open hypotheses.
8. Before sending, reread the report and move every sentence or table cell that states a number, date, role, customer, or ownership fact without a link or verified aVenture structured-record attribution (`aVenture record <slug>, read YYYY-MM-DD`) in that same sentence or cell into Gaps.

## Evidence Rules

- A search-results page or a listing page (a topic, tag, stream, or index page) is never a source; open the article and cite it.
- Source ladder: filings and court or regulator records; then organizations' own pages and announcements; then dated reporting from established outlets; then the person's own profiles, labeled as self-reported. Cite filings from the regulator (such as `sec.gov`) or the issuer's investor-relations page, and the company's own letters, never a data aggregator or a social-media repost of them.
- For an authenticated aVenture structured record with no supporting public URL attached to that field, state the provider, record slug, read date, recorded metric, and coverage in the same sentence or cell; never invent a URL.
- Read every cited source and cite it at the claim it directly supports. Syndicated or copied reporting is one source, not corroboration.
- State the report's as-of date. Resolve conflicting sources by scope and date, and say how.
- Distinguish not disclosed, not found in the sources searched, not applicable, and conflicting.
- When the research budget runs out, write the report from what is established and list the rest under Gaps; never infer a missing figure.

## Writing Rules

- Every sentence or table cell that states a number, date, role, customer, or ownership fact links to the page you read for it (or carries explicit authenticated-record attribution). A claim you cannot cite moves to Gaps.
- A numeric threshold or target appears only with a cited benchmark; otherwise name the metric without a number.
- State each finding once; do not repeat tables in prose.
- Each sentence states a fact, a date, a number, or a judgment tied to evidence.
- Characterize conduct by what the record shows, not by adjectives.
- Never write: "visionary", "seasoned", "proven leader", "serial entrepreneur" without the count, "passionate", "robust", "game-changer", "unlock", "delve", "it's worth noting", "in conclusion", "elite", "unmatched", "iconic", "immense", "massive", "dramatically", "deep-pocketed", "industry benchmark", "dominant", "powerhouse", "aggressively", "superior", "top-tier", "stronghold", or a closing summary that repeats the answer; state the measure instead. Use "leverage" only in its financial sense.
- State uncertainty once, at the claim it affects, with its cause.
