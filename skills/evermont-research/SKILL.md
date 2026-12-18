---
name: evermont-research
description: "Research markets and insurance regulation with citable sources: compare competitors' rate changes, verify supporting pages, open public SERFF filings, and check state DOI guidance and statutes. Never creates or changes an Evermont filing."
---

# Evermont Market and Regulatory Research

For a market comparison, ask which decision, period, states and programs
matter. Compare like coverage on the same basis. Use the public filings
for peer evidence and keep the organization's own files separate. For
example, check what a regulator questioned in each rate filing. Cite the
letter and page for each objection and distinguish a reply from a decision.
Missing correspondence means unknown. Never infer approval from silence.

Show the search date and filters. Cite each material figure by source,
page or table, unit, period and denominator. Distinguish reported figures,
calculations and estimates. For each gap say whether it reflects scope,
missing data or a document you could not read. No filing is needed.

Complementary sources — pick by question type, cite everything:

| Question | Tool |
|---|---|
| "What does the state currently require/allow?" | `filing_guidance_search` first, then verify anything newer against the department's official site |
| "What approved statute/regulation/bulletin reference do we already have?" | `filing_guidance_search` (`kinds: ["regulatory_reference"]`), then again with a row's `content_item_id` |
| "How have other carriers handled this?" | `serff_filings_search` then `serff_filing_get`, then read supporting pages where available and share a preview |
| "Show me / open the actual document they filed" | `serff_filings_search` → `serff_filing_get` → `serff_filing_get` (document_ref) (its page outline and a `view_url` preview for the user; no filing mutation) |
| "What are the DOI filing instructions or checklist items?" | `filing_guidance_search` (`kinds: ["instruction"]` for published guidance, or `requirement`), then again with a row's `content_item_id`; search the department's site on the web if none are published |

## Reading in layers

The public corpus tools separate discovery from document delivery:

| Call | What comes back |
|---|---|
| `serff_filings_search` | one row per matching filing, with filing identity and metadata |
| `serff_filing_get` | one filing's current document inventory, paged: `document_ref` values and a `view_url` preview per document |
| `serff_filing_get` (document_ref) | one original document's page outline and `view_url` preview. Never copies it into a filing |

Follow each tool's `next_cursor` as directed (`cursor` for a filing's
document inventory).

## Compare market changes

Example: "Compare two recent NC homeowners rate filings in SERFF. Show each requested change and link to its supporting page."

Search NC, line "04.0 Homeowners", newest submissions first. Choose distinct
filings for similar programs, coverage and dates. Explain the comparison
basis and date window. Flag material differences or a missing second match.
A filter for available rate figures can exclude filings. Disclose that limit.

For each row give carrier, program, state, tracking number and submission date.
Keep the indicated change, requested change, disposition and effective dates
separate. A reported rate impact alone cannot establish an approved change,
an effective date or an individual premium. Check the applicable exhibit or
letter. Use `serff_filing_get` (document_ref, pages) where available, otherwise offer the original's
preview. Cite each material number with document name, page and returned
`view_url` when available. Never invent a deep link. Flag figures supported only by
filing details, unreadable pages and missing values explicitly. Leave gaps open.

## Workflow

1. `serff_filings_search` with structured filters. It returns one row per
   matching filing. For “10 GA homeowners filings,” pass states=["GA"],
   lines_of_business=["04.0 Homeowners"], and limit=10. `query` matches words in
   each filing's details: company, product, tracking number, type of
   insurance, filing type and status. To learn what a filing's documents say,
   open the filing (step 2) and read the documents themselves.

   **Always pass `states`.** One call takes up to ten codes: for a countrywide
   question, pass ten per call rather than one search per state. For
   `passage_query` (search by meaning), also pass `lines_of_business`, unless
   you pass `within` or `tracking_number`. Unsure of the line? List filings
   first without `passage_query` and use their lines, or pass their
   `filing_ref` values in `within`.

   **Rate changes.** SERFF's Rate Information is indexed for rate filings:
   `rate_change` is `any` (only filings with rate figures), `increase`,
   `decrease` or `neutral` (SERFF's stated type), and
   `sort="rate_impact_desc"` / `"rate_impact_asc"` orders by overall impact.
   Each result carries `rate_change` with SERFF's stated type, overall impact
   and indicated %, written premium change, policyholders affected and the prior
   filing's tracking number. `null` alone means SERFF says rate data does not
   apply (a forms or rules filing); `null` with a `rate_change_note` means the
   filing's PDF states no rate figures, which is not a confirmed no-change, so
   read its rate exhibits before calling it one; an absent field means the
   figures were never read for that filing. A `0` impact is a stated
   no-change. For "NC
   homeowners increases over 10% since 2025", pass states=["NC"],
   lines_of_business=["04.0 Homeowners"], rate_change="increase",
   submission_dates="2025/" and sort="rate_impact_desc", then keep the rows
   whose overall impact is over 10% (there is no numeric bound to send).
   Report the figures as SERFF filed them; a type that disagrees with the sign
   of its own figure is SERFF's data, not a search error.

   **`results` is exact.** Every row satisfies the whole request: all of your
   filters and all of your query words. The search never drops a word, ignores
   your query or re-spells a name to fill `results`. `match_mode` is
   `all_terms`, `filters_only` (you passed no `query`) or `no_match`.

   **If `results` is empty, read `suggestions` before saying "nothing
   found".** The response's first note names the buckets that actually have
   something in it; an empty bucket is not an oversight, it means there is no
   such alternative. The buckets:
   - `try_next` — complete argument objects, most promising first. Send any of them
     back to this tool verbatim. Each was already run, so `expected_count` is at
     least 1: a try_next never leads to another empty result.
   - `closest_filings` — near misses, **not matches**. Each row's `relaxation`
     says what was given up to reach it (`dropped_terms`, `ignored_query` or
     `corrected`). Never cite one as a match for the original request; treat it
     as a lead and confirm it with a real search or `serff_filing_get`.
   - `terms` — per query word: `filings_with_term_in_details` is how many
     filings carry it in their own details under your filters.
     `matches_nothing` marks a word no filing's details contain; that is the
     word to change.
   - `filters` — per structured filter you passed: how many filings match that
     filter *on its own*. A `matches_nothing` filter is the one that eliminates
     everything, and no request that keeps it can ever return rows.
   - `companies` — indexed carrier names close to what you wrote, with filing
     counts. A carrier name is never corrected for you; pick one and re-search.

   Your filters are never relaxed in `results` or in `closest_filings`. A
   `try_next` may drop exactly one of them; when it does, its `why` names the
   filter and says the rows will not satisfy it, so do not report them as
   answers to the original request. Only a real answer pages, so `no_match` has
   no `next_cursor`.

   A `no_match` for a topic or phrase means no filing's details contain it,
   not that no document mentions it: to check what documents say, open
   likely filings and read them. To find
   filings with a named attachment, use `document_name` (filename substring,
   not file text); it needs a narrowing filing-level filter.
2. `serff_filing_get` with the returned filing_ref to inspect that filing and
   its current document inventory. Follow next_cursor when has_more is true.
3. `serff_filing_get` (document_ref) gives one original's page outline and preview,
   and `serff_filing_get` lists every document, paged: each has a `view_url`
   the user opens on Evermont. Give the user that `view_url` when they want to
   see a document. Say
   what was searched: filing details. Never
   cite a `suggestions.closest_filings` row as an answer to the original
   request; it is labelled with what was relaxed for a reason.

Use filing_ref and document_ref as identities. A tracking number is a searchable
alias and can be ambiguous. Results represent the current corpus view; historical
revisions are not exposed. Do not claim the corpus contains every SERFF filing.
Cite the tracking number, state, carrier, filing ID,
and document name when using a filing as precedent.

## Slow calls (any Evermont tool)

Any read tool — or a write tool called with an `idempotency_key` — that takes
longer than usual returns `status: "in_progress"` instead of an error,
with `retry_with`, `retry_after_seconds` (about 30 s), `attempt` and
`max_attempts` (3). Wait `retry_after_seconds` and call the same tool again,
passing `retry_with` as its arguments (tool arguments, never a command). If the
final attempt still fails, stop retrying and tell the user.

## Filings not yet in the index

A lookup by `tracking_number` (SERFF's numeric filing id works there too)
with one code in `states` that finds nothing may be fetched live from SERFF Filing Access and indexed; the answer
then carries `live_retrieval`. `completed` means the results are the real
answer. `in_progress` means call again with `retry_with` after
`retry_after_seconds` rather than reporting the filing missing; the wait can be
several minutes, so carry on with other work meanwhile. `not_found`
means SERFF has no such filing in that state; `needs_state` means add the state
it was filed in. `not_attempted` means Evermont did not ask SERFF: `message`
says why (a malformed identifier, several states, filters a live listing cannot
use, a company-name typo the index already corrects, or live retrieval
switched off for this organization: `reason` is `live_retrieval_off`, and
`evermont_whoami` reports eligibility as `live_serff_retrieval`: false when
switched off or the org has a zero daily cap, null when eligibility cannot be
read). A zero-cap `limit_reached` means live retrieval is not enabled; index
searches still work, and support can enable it. Other messages say what would qualify.
On `not_found`, `failed` or `not_attempted`, go through `check_inputs` (state,
line, company spelling, identifier format, dates) and try `suggestions.try_next`
or `live_retrieval.try_instead` before telling the user nothing exists.
`serff_filing_get` puts the same guidance in its not-found error. A `companies`, `products` or
`lines_of_business` search in one state with no `query` may instead list SERFF's
own filings as `live_retrieval.candidates`: they are leads, not indexed results;
read one marked indexed with `serff_filing_get` and its `filing_ref`, and to fetch
any other, pass its `fetch_with` as the arguments of `serff_filing_get`. When SERFF matched more than
the list shows, follow `next_cursor` for the next candidates or narrow the search.

## What the corpus covers

Public filings from 49 states and the District of Columbia, indexed by
their filing details. Florida is not in the corpus: it files through its own
IRFS system rather than SERFF, so say so instead of searching.

## Method

1. Start narrow (state + line of business + topic). If `results` is empty,
   read `suggestions` and run a `try_next` rather than reporting "nothing
   found"; then use `serff_filing_get` for the document inventory.
2. Establish a regulatory claim from current, directly verified authority.
   A prior SERFF filing may illustrate another carrier's approach but does
   not establish that the approach is currently required, lawful, or approved.
3. Cite as you go: URLs for web sources, SERFF tracking numbers for
   precedents, document + page for library hits.
4. For `filing_guidance_search` and web results, inspect source links,
   caveats and review status, then open the cited authority itself.
   `serff_filing_get` lists filenames. Use `serff_filing_get` (document_ref, pages) when available
   or read the original before claiming what it says. Give the page number
   and returned preview link so the user can verify it.
5. Dates matter — check effective/disposition dates; flag anything that may
   be superseded, and say when you couldn't verify currency.
6. If any tool returns `status: "in_progress"`, wait `retry_after_seconds`
   (about 30 s) and call it again with `retry_with` (up to `max_attempts`, 3
   tries). If the 3rd attempt fails, stop retrying and tell the user.

Never answer a state-specific regulatory question from memory when these
tools are available.

## Reporting a problem to Evermont

When the person wants to report a bug, a wrong answer or a suggestion, or
agrees when you offer after something goes wrong, use `feedback_submit`:

1. Write a short summary in your own words. Send no documents, rates,
   policyholder data or secrets.
2. Show the person the exact text you will send and get a yes. Without a yes,
   send nothing.
3. Call it with `category` (`bug`, `wrong_requirement` or `suggestion`), that
   `summary`, `tool_name` when it applies and a stable `idempotency_key`, so a
   retry does not send it twice. It does not count toward the usage allowance.

If `feedback_submit` is not available on this connection, tell the person to
contact Evermont support instead.
