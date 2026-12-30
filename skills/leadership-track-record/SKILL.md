---
name: leadership-track-record
description: "Use only when asked for a track record of a founder, executive, or investor: a verified, dated role history, outcomes during each tenure with careful attribution, board seats and investments, public record matters, and unverified claims flagged. For a full single-person diligence dossier, use `person-investment-dossier` instead."
metadata:
  title: Track record
---

# Track Record

The deliverable is a verified account of a person's professional record, so a reader deciding on a hire, a board seat, an investment, or a partnership sees what the person did, what happened while they were there, and what remains unverified. It covers professional conduct only.

## Inputs

- The subject: an aVenture person URL or a name. The URL wins when both appear.
- Role or decision it informs (optional): weight the analysis toward evidence that bears on it.
- Context (optional): facts or constraints the reader supplied.

Apply the optional inputs and the context through every step; the defaults below apply only where they are absent.

For a fuller review, including comparisons with peers, who controls the company, and questions for independent references, use `person-investment-dossier`. Before research, load `aventure-cookbook` and apply §9 Analyze Business Implications.

## 1. Pin the Person

1. Use available aVenture reads first, passing `format="json"` on MCP calls (or `--data` / `--json` on CLI) so nested role, round, and investment arrays are never truncated:
   - Known `aventure.vc/people/<slug>` or external profile URL: call `getPersonLookup` (`aventure_read`), then `getPerson` (`pathParams.personId`) when an id is returned.
   - Read-only name lookup: call `searchPeople` or `searchNaturalPeople` to compare identity disambiguators before reading detail.
   - Pull full sub-resources in parallel before any web search: `getPersonGraph`, `getPersonInvestorActivity`, `listPersonEntityAssociations` (unfiltered by current status), `listPersonInvestments`, `listPersonUrls`, `listPersonAddresses`, `listPersonBlogPosts`, `listPersonRepositories`, `listPersonUniqueIds`, and `listNews` (`query: {"owner.personId": "<personId>"}`).
   - Make these reads before any web search. Without an aVenture tool, follow Surfaces and Setup (`aventure` §1 step 2). For identity without a matched record, follow `aventure-cookbook` §1.
2. Confirm identity before collecting. Keep a source only when it matches the person's organization, role, and period, through a linked profile or an identifier where one exists. A name or a photograph alone does not establish identity.

## 2. Build the Role History

For each role: organization, title, start and end dates, and the source. Prefer filings, the organization's own pages, and dated announcements over self-published biographies. Mark each role confirmed (a filing, the organization's own record, or dated reporting) or self-reported (only the person's own biography or profile). An employer's announcement confirms an appointment; it does not independently confirm a claim about the person's performance. Confirm each current role, with every co-holder of a shared role, from the organization's own team page, `listEntityPersonAssociations`, or a dated announcement within the last six months; an aVenture people list is a lead until confirmed at source. Founders are named from the organization's own history or filings.

## 3. Check What Happened and What the Person Did

1. For each significant role, read the organization's stored record (`getEntityLookup` / `getEntity`, `listEntityFundraiseRounds`, `listEntityInvestors`, `listEntityValuations`, `listEntityPersonAssociations` with current and historical roles) plus primary web filings (`lookupSecCompany`, `searchWeb` / `getWebSearchJob`) and collect measurable events during the verified tenure, each metric at its latest figure (a superseded figure appears only beside the current one): funding raised, revenue or customer milestones, launches, acquisitions (announcement and completion dates apart), layoffs, shutdowns, regulatory actions, and C-suite/co-founder leadership departures.
2. For material outcomes, establish the baseline the person inherited, the tenure length, the responsibilities, co-executives sharing authority, and the market or capital-cycle context. Separate inherited momentum, co-founder/team contribution, and effects that appeared after the person left. Do not invent a comparison no source supports.
3. Report company events during a tenure as tenure outcomes. Credit or blame the person only where a source documents their contribution, and say whether that source is independent or an interested party. Title and timing never establish causation.

## 4. Check Board Roles, Ownership, and Legal History

- Board seats, advisory roles, co-investors, and angel or venture investments, from `getPersonGraph`, `listPersonInvestments`, `getPersonInvestorActivity`, and filings; look for business ties that could create a conflict.
- Public statements, technical work (`listPersonRepositories`, patents, RFCs), and published work (`listPersonBlogPosts`) relevant to the role, dated and linked.
- For public companies, compare voting rights with economic ownership, review the Summary Compensation Table, and distinguish Form 4 sales under Rule 10b5-1 plans from other sales. For private companies, check when shareholders can sell, which executives have left, and relevant licenses. For closely held businesses, check legal standing, licenses, and who can run the business if the owner leaves.
- For legal or regulatory matters, use court records, regulator releases, or established outlets reporting on them. For each, give the jurisdiction, proceeding number, who was named, what the latest verified decision or filing says and when it was filed, and whether there is an appeal. Separate proceedings against the company from those against the person. Label allegations as allegations. Keep search records under `aventure-cookbook` §11.
- Exclude personal life, family, health, home location, and anything not tied to professional conduct.

## 5. Write the Report

Date the report per `aventure-cookbook` §10 Write the Report. Then include Markdown tables tailored to the available evidence:

1. **Answer**: three to six sentences on what the person did, what the record supports, and what matters most to the reader's decision.
2. **Roles and results**: Organization, Role, Dates, What they inherited, What changed, What they did, Source. Identify self-reported roles where used.
3. **Board seats and investments**: Organization or fund, Role, Date or round, Ownership stake, Possible conflict, Source.
4. **Who runs and controls the company**: who makes decisions, who has left, and who could take over, as relevant to the business.
5. **Legal and regulatory matters**: include documented proceedings under §4. Omit the table if there are none to report.
6. **Claims that need checking**: material differences in dates or titles, performance claims, or roles known only from the person's own account.
7. **Open questions**: facts that could change the decision, what would settle them, and specific questions for people outside the subject's reference list.

## Evidence Rules

Apply `aventure-cookbook` §11 Evidence Rules and §10 step 13 for aVenture records without a public link to the cited fact.

## Writing Rules

Write the report under `aventure-cookbook` §10 Write the Report. Domain bans: "visionary", "seasoned", "proven leader", "passionate", and "serial entrepreneur" without the count. Characterize conduct by what the record shows.
