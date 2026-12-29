---
name: aventure
description: "Use to read aVenture research data on private companies, founders, investors, funding rounds, and news through its API, CLI, or MCP server."
metadata:
  title: aVenture
---

# aVenture

aVenture holds research records on companies (including products, services, and funds), people, and news, plus their funding rounds, investors, relationships, and text. Each operation has three projections: a REST call on `https://api.aventure.vc`, an `aventure` CLI command, and an MCP tool call. Docs: https://docs.aventure.vc (agent index: https://docs.aventure.vc/llms.txt).

## §0 MCP Quick Path

1. An aventure.vc URL, website, domain, or slug resolves in one `aventure_read` call: `{"operationId": "getEntityLookup", "query": {"url": "<url>"}}` (or `"query": {"slug": "<slug>"}`); a person uses `getPersonLookup`.
2. The returned EntityDetail already holds names, text, links, `fundingDetail`, `fundraiseRound`, `newsArticle`, `person`, and `research`; never re-read it with `getEntity`, `searchEntities`, or `getEntityResearch`, or web-search a fact it holds.
3. Read a sub-resource (§4.1) only for a section the detail omits or truncates, passing the returned id as `pathParams.entityId`. Coordinate independent reads at one pace, using server-provided pacing hints before dispatch.
4. Call `aventure_help` with `"resolve": true` only when this skill names no operation for the task.
5. After an unknown-`operationId` error, use one of its suggestions (§2).
6. A question across companies, people, and news follows §7 item 2's filter-first search route; use synthesis only when filters cannot answer.
7. When an indexed news article (`newsArticle` or `listNews`) or web source reports a newer or missing detail (such as a recent funding round, investor, role, or URL) not yet reflected in the structured profile fields, cite both and explain the difference. Propose a record change only when the user asks for one (§4.2).

## §1 Surfaces and Setup

1. Every call needs a free or paid aVenture account; sign up at https://aventure.vc/sign-up.
2. Use the surface the user named, else the one already connected in this session:
   - CLI: `npm install --global @aventurevc/aventure-cli` (Node.js 24.22.1 or newer within 24.x), then `aventure auth login` on a local desktop with a browser, or `aventure auth login --key --no-browser` (browser-approved API key) over SSH or on a headless host because bare `auth login` binds a `127.0.0.1` loopback callback unreachable from another host. Non-interactive shells take an API key from https://aventure.vc/settings/api-keys in `AUTH_TOKEN`.
   - MCP: the hosted server `https://mcp.aventure.vc/mcp`, Streamable HTTP, browser OAuth sign-in through its advertised authorization server. Clients register themselves, so leave client ID and secret blank. Claude Code: `claude mcp add --scope user --transport http aventure https://mcp.aventure.vc/mcp`, then `/mcp`, select `aventure`, and sign in. Codex: add `[mcp_servers.aventure]` with `url = "https://mcp.aventure.vc/mcp"` and `omit_tools_from = ["deferred"]` to `~/.codex/config.toml` (the second line lists the aVenture tools up front instead of deferring them behind tool search), then run `codex mcp login aventure` and sign in. Other clients: https://docs.aventure.vc/mcp
   - API: `Authorization: Bearer <api-key>`. Quickstart: https://docs.aventure.vc/quickstart
   - None connected: ask the user to connect one of these three. Until then, read only an aventure.vc profile URL the user supplied: profile slugs cannot be derived from a name, and site search is open to agents only through the MCP server, CLI, and API.
3. Never print, log, or echo a key or token.
4. A `401` means the sign-in is missing or expired; the error `detail` names the fix. CLI: apply the per-check fixes `aventure auth status` reports, or have the user run `aventure auth login` locally (`aventure auth login --key --no-browser` over SSH or on a headless host). MCP: have the user reconnect the server (step 2), then retry once. API: the user supplies an API key through `AUTH_TOKEN` or their secret store, never pasted into chat. A `403` is a valid credential without access; signing in again does not change it.

## §2 Find the Operation

1. Represent the task as one operation: its `operationId` (or method and path), path parameters, query, and body.
2. CLI: `aventure help catalog "<words>" --format compact`, then `aventure help <command>` for exact flags and inputs offline. `aventure help ask "<question>"` answers a plain-language question with citations or abstains.
3. MCP: `aventure_help({ "q": "<task>", "resolve": true })` names the tool (`aventure_read` or `aventure_job`), the `operationId`, and each input's slot: `pathParams`, `query`, or `body`. A plain-language platform-help question runs `askHelpQuestion` through `aventure_read`.
4. CLI root commands: `lookup` for identification (§4), `<record> search`, `<record> get`, and `news list`.

Prohibited:
- Guessing a flag, `operationId`, input name, or slug; after one rejection, copy the exact name from the error's suggestions or the catalog.
- Broad `--help` sweeps, or calling a command absent because a sweep did not show it.
- Bulk-fetching live public profile pages to gather a layout or name-length sample: read a bounded sample through the aVenture API/CLI (at most 50 records) instead of scraping hundreds of web pages or retrying 503 responses in an unbounded loop.

## §3 Start Here

1. The first call is the task call: the operation §0, §4, or §4.1 names, else the one §2 finds. Never open with a health, status, auth, or help probe; an auth failure reports itself.
2. Read §3.1 before calling any record absent.

## §3.1 Visibility and History Filters

1. Default reads return current, visible rows. A `404` or empty page may be filtered until the command's flags rule out inactive, historical, non-renderable, and hidden rows.
2. `--include-inactive` widens `urls list`, `texts list`, `blog-posts list`, `entities addresses list`, and `entities classifications list`, and adds historic and non-primary rows to `entities relationships list`. `entities people list` filters `--is-current true` by default; ended roles need `--is-current false` there or read unfiltered from the person side on `people entities list`.
3. A ProblemDetail title such as `… Exists but Is Not Public` or `Product Not Public: Missing Provider Relationship`, or help text saying a row returns only when its counterpart is published, means the row exists behind a visibility gate: not absence, not a defect.
4. A field missing from a response is a projection choice until the command's `--include-*` flags are tried.

Prohibited:
- Reporting a record absent from a default read while an unused widening flag exists, or a visibility-gated `404` as a bug.

## §4 Identity Lookup

Objective: resolve a name, URL, or id to one record, refining ambiguity with first-party evidence.

1. Choose the narrowest identity surface:

   | Input | CLI | MCP operation / tool |
   |---|---|---|
   | Existing records by name, without filing | `aventure entities search --entity-name "<name>"` or `aventure people search --person-name "<name>"` | `searchEntities` / `searchPeople` via `aventure_read` |
   | Universal lookup, when filing a proven missing subject is intended | `aventure lookup --name "<name>" --url "<owned-url>" [--kind ENTITY|PERSON] ...` | `lookupRecord` / `aventure_job` (it can file a missing record) |
   | aventure.vc URL, slug, website, domain, or person URL; full detail on every plan (§0) | `aventure entities lookup-exact get --url "<url>"` (or `--entity-slug`), `aventure people lookup-exact get ...` | `getEntityLookup` / `getPersonLookup` via `aventure_read` |
   | One outcome per supplied entity id, slug, or URL | `aventure entities lookup-matches --entity-id|--slug|--url ... [--compact true]` | `lookupEntityMatches` / `aventure_read` (send `compact: true` for identity only) |
   | Detail pages for a batch of known identifiers | `aventure entities lookup-batch ...` or `aventure people lookup-batch ...` | `lookupEntityBatch` / `lookupPersonBatch` via `aventure_read` |

   For an existing-record read, use name search to find candidates, compare their identity fields and evidenced URLs, then read the confirmed id or exact URL. Search results are candidates, not identity verdicts; an empty page means no visible match for those filters (§3.1), not permission to file. Do not switch a read-only request to universal lookup after a miss. Universal lookup can file a record; use it only when that effect is intended, not for an ordinary read or read-only name sweep.

   `lookup-matches` is lossless: every input returns `MATCHED`, `AMBIGUOUS`, or `MISSING`. Send `--compact true` (MCP `compact: true`) when you need only the outcome and `detail.core`: it returns core identity and own-profile sections without research, news, people, or fundraising history. Omit it for the full record. Batch detail reads may silently omit unresolved identifiers. A website or domain starts with `lookup-exact get`; after its `404` without a §3.1 visibility title, keep an existing-record request on the read-only search path. For universal lookup, send `--name`, at least one subject `--url`, or both: a company URL alone (website or social profile) resolves without a name, and a URL sent as `--name` is read as a URL. A defunct subject without a live website (an acquirer, a merged predecessor) also sends its Wikipedia article as `--url`: stored Wikipedia rows are identity keys, while name matching drops symbols such as `@` (`@Home Network` never matched `At Home`).

   ```bash
   aventure lookup --kind ENTITY --name "<company-name>" --type-record "Company" --url "<website>" --url "<linkedin-url>" --location "<city, country>" --context "<industry>" --source-url "<article-url>"
   ```

   Select the subject's evidenced `typeRecord`: an operating company (bank or insurer included) uses `Company`; an investor `Investment Firm`, or `Fund` for a named vehicle; a named division `Business Line`; an offering `Product` or `Service`. A typed lookup also finds a same-family neighbor type (a `Business Line` lookup finds AWS stored as `Company`); an offering lookup returns only offerings. An offering sends `--type-record "<Product|Service>"`, its official offering URL, `--context` with its description and provider name, and `--product-service-provider-id "<evidenced-provider-uuid>"` only when that id is known. `context` adds at most 512 characters of facts and never scopes the lookup; only `typeRecord` and `productServiceProviderId` do, in the `lookupRecord` body too. `aventure lookup` takes `--kind ENTITY|PERSON`. A `--from-file` body uses the same field names, and `url` is a JSON array even for one value, while `sourceUrl` is one URL string. Send every clue beside `name`. `url` holds only subject-owned pages, a LinkedIn profile included; an article page goes in `sourceUrl`; a LinkedIn or X post goes in neither.
2. Act on `status`; a match with `languageModelSettled=true` schedules no enrichment, so confirm the record before writing to it:

   | `status` | Next action |
   |---|---|
   | `MATCHED` | Validate `match.record.typeRecord` against the requested type's family before using its id; a family neighbor is the subject, and its stored type goes to a type correction. For an offering, check its current `productService` provider relationship (`entities relationships list` on the offering id) against the evidenced provider; a provider learned from the match needs independent first-party binding evidence. Read full detail by id for omitted identity fields. A type or provider mismatch leaves the offering unresolved for the owning conflict workflow. |
   | `NO_MATCH` | `officialUrl`, when present, is the subject's website. A URL-only miss reads the subject's name from its own site. The public lookup may add a proven new subject as a new record under its site's brand, a company public and a person hidden unless `--publish-created` says otherwise; when `created` appears, use `created.owner` and never create it again. The new record may be unresearched, so do not require an `enrichmentRunId`; request research separately when needed. A platform or profile URL (`github.com/<x>`, `linkedin.com/in/<x>`) never names a subject, and an archived page never files. Without `created`, `detail` says why nothing was filed; if it says a record may still be filed, look it up again before any create. Before any create, send each former, alternate, or legal name the subject's sources state to `aventure entities search --entity-name "<name>" --data`, which matches stored brand, legal, and alias names; a hit reruns this lookup with the hit's `aventure.vc` slug, and only that rerun's `MATCHED` binds the record, because a name-only record holds no URL the lookup can match (`Ask.com` missed the stored `Ask Jeeves`). |
   | `NEEDS_REVIEW` | Compare every plausible candidate, including lower-ranked ones with distinguishing facts, on URLs, identity fields, roles, investments, and provider relationships against independent sources that bind those facts to the subject; a candidate URL is subject-owned only when such evidence binds it. Refine the lookup with every evidenced clue. A remaining `NEEDS_REVIEW` is abstention, not an identity ruling: report the unresolved candidates and the missing evidence. |

3. `aventure lookup --name "<exact id, ticker, LEI, EIN, CIK, handle, or slug>" --exact true` resolves without a model call, answers `NEEDS_REVIEW` when several records hold that identifier, and answers `404` on no match. `aventure entities brand get --url <url>` is the thin brand/logo/link read. A page with an unknown subject goes to `aventure search link --url "<url>"`. Details: https://docs.aventure.vc/lookup
4. For discovery, follow §7 item 2's search route. On natural search, `--mode exact` and `keyword` skip the planner and its rate limit, not the free tier's daily search allowance; read `natural`'s `interpretation`, `confidence`, and `unsupported` before trusting scope. A typed filter flag is a hard constraint the planner cannot override. For peers of a known company, follow Competitors and Peers (`aventure-cookbook` §6).

Prohibited:
- Replacing `typeRecord` or `productServiceProviderId` with provider prose, inventing a provider id, or treating a provider Company match or shared domain as the offering identity or proof of an offering duplicate.
- Passing a candidate-owned URL as subject without independent binding evidence, choosing a candidate without evidence settling its identity, or treating `NO_MATCH` as proof outside the credential's view.
- Treating name-search candidates as confirmed identities without checking their evidence. Existing-record name search is the read-only path above; it is not universal lookup. For universal lookup, do not substitute casing variants, guessed domains or slugs, or web searches, or repeat those after `MATCHED` or `NO_MATCH`, beyond the `NO_MATCH` row's source-stated name check.
- Repeating a `lookup-exact` read on the same identifier after its `404`.
- Reading an entity lookup's `NO_MATCH` on a person's name, or on a type outside the subject's family, as absence.

## §4.1 Related Records

Parenthesized names are MCP `operationId`s for `aventure_read` (`personId` replaces `entityId` for people).

1. Relationship lists (`listEntityRelationships`) default to current, primary rows; `--type "<catalog type>"` narrows to one type. `entities relationships get` (`getEntityRelationship`) reads one by `relationshipId`, an integer row id, never a record id. `entities relationships types list` (`listEntityRelationshipTypes`) is the relationship catalog. A `parent` row stores source as parent, target as child; an `affinity` row stores source as member, target as provider.
2. Funding reads key on `--entity-id` = the company that raised the round, never the investor. `entities fundraise-rounds list` (`listEntityFundraiseRounds`) lists its rounds; `entities fundraise-investor-joins list` (`listEntityFundraiseInvestorJoins`) lists who invested, as `investor.entityId` or `investor.personId`. Both take `--round "<label>"` (such as `Series B`).
3. `entities investors list` (`listEntityInvestors`) lists a company's backers; `entities investments list` (`listEntityInvestments`) and `people investments list` (`listPersonInvestments`) list what an investor or person backed. Every company an investor backed is `entities investments list --entity-id "<investor-id>" --latest-per-entity true`, filtered client-side by HQ or other fields; an investor-filtered search can miss portfolio companies that list reads return.
4. Company-to-person roles read from either side: `entities people list` (`listEntityPersonAssociations`) and `people entities list` (`listPersonEntityAssociations`). `--association-id` is the integer role row id.
5. A company logo is `core.image.logoSquare` with `isMonogram=false` on `entities get` (`getEntity`); a Product or Service without its own shows its provider's logo there, so its own logo is `entities logo get` (`getEntityLogo`), which answers `404` when it has none. A photo is `image.picture` with `isMonogram=false` on `people get` (`getPerson`). A monogram means no real image is stored.
6. A company's news is `news list --owner-entity-id "<entity-uuid>"` (`listNews` with `query["owner.entityId"]`; `owner.personId` for a person), including articles reached through its products and services; `entityMentionResolved` on `news get` marks a direct link.
7. Similar companies: the summary read (`listEntitySimilarSummaries`) is the default for a peer set and the full read (`listEntitySimilarEntities`) is for the subject or one named peer; Competitors and Peers (`aventure-cookbook` §6) owns the choice. A row is a lead: keep a rival only when evidence places it in the same buyer job.

## §4.2 Request Research or Record Updates

1. `aventure research runs create --url "<official site or profile URL>" --name "<name>"` (`createResearchRun`; MCP `aventure_job`) queues aVenture's own research run, owned by the caller. A URL a record owns refreshes that record; any other URL researches and adds a new one. A new run reserves one `company` or `person` research unit, spent only once the run saves a research write and returned when it ends without one; a run already queued for that subject returns uncharged. `--user-prompt` says what to check first.
2. File a run only when the user asks to update the record, asks to research a company after a `NO_MATCH`, or picks among namesakes found on the web; make no unsolicited offer. When outside evidence differs from aVenture's record, cite both and explain the difference (§0 item 7); propose a record change only when the user asks for one. One run per chosen subject. A `409` means the URL matches several records: settle identity through §4 first.
3. `aventure research runs get --run-id "<id>"` (`getResearchRun` via `aventure_read`) reports progress; the caller is notified on completion. Then read the record through §4.
4. A known record id updates through `aventure entities enrichments enrich --entity-id "<id>"` (`enrichEntity` via `aventure_job`) or `aventure people enrichments enrich --person-id "<id>"` (`enrichPerson` via `aventure_job`), at the same cost. When the observed detail comes from an indexed news article (`newsUrlOriginal`), a search snippet whose full page you have not read verbatim, or covers people/team, products, or descriptions, pass `--user-prompt "<observed detail and source URL>"` (`body.userPrompt`).
5. When updating an entity with facts whose external source page you already read verbatim (founding year, website or social URL, address, or funding round and investors), pass `finding` on `enrichEntity` or `createResearchRun` (`taskPresetKey` defaults to `apply-cited-findings`), one entry per fact, each with `statement` (the fact, in plain words), `sourceUrl` (the external page that states it, never an aVenture page), and `quote` (the page's own sentence or clause of at least 20 characters that states it, copied verbatim); add `gateId` only when known. The CLI takes this via `--finding-statement` / `--finding-source-url` / `--finding-quote` or `--from-file` on `entities enrichments enrich` or `research runs create`. The run reads each page, writes only the facts whose quote it finds there, cites that page, and lists every rejected fact with its reason; it costs one research unit like any run. Keep each statement to what its quote says.

## §5 Results and Errors

1. Output: `--text` compact lines (terminal default), `--data` JSON (piped default; use it for exact fields), `--json` envelope, or `--csv` rows from any command. Exit `0` means `ok: true`. A CSV, spreadsheet, or file of directory companies, investors, or people is one `directory exports create` call (MCP `createDirectoryExport`): `--csv`, or `--xlsx --to-file <path>`, up to 100 rows per page, each row counting as one company or person view.
2. The envelope holds `ok`, `summary`, `data`, `warnings`, `counts`, and on failure an RFC 9457 ProblemDetail with `detail` and `traceId`; an `ok: false` envelope still holds the fix.
3. Output past 50 KB is truncated, keeping ids and references; read the needed section through its sub-resource or a narrower page or filter. A field missing from truncated or compact output is not absent from the record. A page whose rows were cut to fit has no `data.nextCursor` (following it would skip the cut rows): read every row in the file named by `truncation.spill.spilledTo`, then continue from `truncation.spill.nextCursor`; when neither cursor is present, run the read `truncation.recovery` names to get the whole page before treating it as the last. Keep `--size` unchanged for the whole walk: a cursor is only valid for the size that issued it.
4. Treat a ProblemDetail as correction: change exactly the input it names and retry once only when the request is safely retryable; never retry an allowance or billing refusal, or replay a mutation whose outcome is uncertain. Use a suitable free alternative when available. When a refusal prevents completion, report the blocker and its `traceId`.
5. The CLI and MCP wait on a `202` job (a timed-out lookup's included) up to the request deadline (110 s default), reporting a failed or canceled job as a failure. A job still running at the deadline returns a summary naming its `GET` status route; poll exactly that route instead of resending the lookup: `lookup jobs get --job-id "<id>"` for an article or bulk name lookup. For a pending web search with a job receipt, wait for `Retry-After` and poll `web searches jobs get --job-id "<id>"`. A `503` without a receipt is not proof of failure. Do not start a second search to check the first; only replay under the operation’s original idempotency contract.
6. Before dispatching further work, use server-provided pacing hints and coordinate one pace across parallel calls. Let the client handle routine waits; respect `Retry-After` for safely retryable transient reads within the deadline. Give only requested results and their attribution, not unsolicited waits, limits, prices, or purchase options. At the deadline, state what remains incomplete and any known status; never claim completion.
7. TypeScript consumers import `@aventurevc/api-schemas`; when it and the live API disagree, trust the API.
8. If a CLI/MCP error or sandbox restriction leaves you with no aVenture record, say explicitly that no aVenture record was read and label any web-based answer as external evidence.

Prohibited:
- Retrying allowance or billing refusals, replaying an uncertain mutation, or parsing compact text as JSON.

## §6 Reading Record Fields

1. `nameBrand` is the customer-facing name, `nameLegal` the legal or securities name, `nameAlias` the other spellings.
2. A Delaware or registered-agent address is the legal seat (`domicile`), not where a company operates. An incorporation or funding date is not a founding date.
3. A news `excerpt` is null when the source feed supplied no description; the full text is `content` on `news get`.
4. Stored facts carry sources; cite the record and its source URL when reporting them.

## §7 Plans, Costs, and Usage Limits

1. For a plan/cost question, read `aventure help ask "What does the free plan include and what costs money?"` (`askHelpQuestion` via `aventure_read`) and `aventure billing plans list` (`listPlans` via `aventure_read`) before any web fallback; cite their answers for current limits and prices. For the caller's own usage, read `aventure billing subscription get` (`getBillingSubscription`).
2. Search route, filters first (also when the caller's plan is unknown):
   - **No search allowance used:** start with `aventure entities search --text-search "<keyword>"` (`searchEntities` via `aventure_read`), adding explicit filters as flags; combine matching records with the related people and news reads in §4.1. Exact URL/slug lookup follows §4. These routes do not generate a synthesis answer.
   - **Daily search allowance:** federated search (`searchFederated`), including keyword mode, and natural entity/people search (`searchNaturalEntities` / `searchNaturalPeople`), including exact/keyword modes, are open to free plans up to the free tier's daily search allowance (the daily search limit `billing plans list` shows for the free tier; paid plans show none and have no daily search limit), after which a free account gets `402 subscription_required`. A cross-record question uses `aventure search '<question>' --layer synthesis` (MCP `aventure_read`: `{"operationId":"searchFederated","body":{"query":"<question>"},"query":{"layer":["synthesis"]}}`); consume its record pages, cited answer, and related searches together, and respect an abstention. Description discovery uses `aventure search natural entities --query "<text>"` or `search natural people`.
   - Access is not metering: a free account gets a daily allowance of name identifications per UTC day, then `402 subscription_required`. Full-detail entity/person reads, including exact URL lookups, charge one view per distinct record per UTC month; repeats in that month are free. Free view allowances can reset daily when the billing catalog sets them to `DAY`; paid view allowances reset monthly. Check `aventure billing plans list` for the served limits and periods. Do not describe all name search as paid or no-paid-plan access as unmetered.
3. A `429` with code `billing_allowance_exhausted` means the plan's metered-read allowance is spent: do not retry. If it prevents completion, state what remains incomplete and when work can resume. Only if asked about limits or billing, explain optional additional usage at https://aventure.vc/settings/subscription#additional-usage; no-purchase directory tools never include purchase links or offers. Change a plan only after the user confirms plan and price.
4. Commands and MCP tools that change data appear only for allowed credentials and take effect immediately; run one only when the user asked for that change.
