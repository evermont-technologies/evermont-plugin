---
name: evermont-serff-corpus
description: "Search, inspect, and directly download public SERFF filings from Evermont's read-only corpus without creating or changing an Evermont filing."
---

# Evermont SERFF Corpus

These tools read Evermont's copy of the public SERFF corpus. They are
independent of the customer's filing workspace: none of them creates, uploads,
edits, or attaches anything to an Evermont filing.

## Workflow

1. `serff_filings_search` with structured filters. It returns one row per
   matching filing. For “10 GA homeowners filings,” pass states=["GA"],
   line_of_business="04.0 Homeowners", and limit=10. `query` matches words in
   each filing's details: company, product, tracking number, type of
   insurance, filing type and status. To learn what a filing's documents say,
   open the filing (step 2) and read the documents themselves.

   **Always pass `states`.** One call takes many states: for a countrywide
   question, pass about ten codes per call rather than one search per state.

   **Rate changes.** SERFF's Rate Information is indexed for rate filings:
   `rate_impact_min` / `rate_impact_max` (percent; -100 to 0 for decreases),
   `rate_change_type` (Increase, Decrease, Neutral), `has_rate_info` (true keeps
   only filings with rate figures) and `sort="rate_impact_desc"` / `"rate_impact_asc"`.
   Each result carries `rate_change` with SERFF's stated type, overall impact
   and indicated %, written premium change, policyholders affected and the prior
   filing's tracking number; `null` means the filing changes no rate (a forms or
   rules filing) and an absent field means SERFF's rate figures are not
   available for that filing. For "NC
   homeowners increases over 10% since 2025", pass states=["NC"],
   line_of_business="04.0 Homeowners", rate_impact_min=10, date_start="2025-01-01".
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
3. `serff_filing_get` with `zip: true` gives one short-lived link to a ZIP of
   every current document, plus a manifest with each file's `path_in_zip`. Use it when the
   user wants the filing rather than one document: one link, one click. It
   builds the archive on demand, so do not call it speculatively.
   `serff_filing_get` (document_ref) previews one original, and `serff_filing_get`
   lists every document, paged: each has a `view_url` the user opens on
   Evermont, with no download link. Give the user that `view_url` when they
   want to see a document. Pass `download: true` only when the user asks to
   download or save the files, or when you must fetch a file to read it
   yourself; then each also returns a temporary link. If the archive
   is unavailable (`zip.status` says why — too large, or a build failure)
   the same call returns per-document links instead. Links expire. Say
   what was searched: filing details. Never
   cite a `suggestions.closest_filings` row as an answer to the original
   request; it is labelled with what was relaxed for a reason.

Download calls (`serff_filing_get` with `zip: true` or `download: true`, and
`serff_filing_get` (document_ref) with `download: true`)
return URLs, not saved files. When the client permits network
downloads and local file writes, fetch the requested originals into the
`download_folder` path under the agent's current working folder (or the user's
chosen base folder). This is a relative path such as
`serff filings/GA/123`: state and filing identity keep
different filings separate. Use that same per-filing folder whether saving one
document or a whole filing. For a whole filing, fetch the ZIP and extract it
into that folder — its internal folders follow the SERFF sections and
`manifest.json` lists every file. Preserve clear, safe document names without
overwriting existing files, and verify each file was saved before saying it
was downloaded. If the agent cannot fetch or save files, give the user the
single ZIP link (one click gets the whole filing) and explain that they can
download it themselves or, if they prefer, enable the needed network/file
access for the agent. Do not change client permissions without the user's
choice, and do not mistake a returned link for a downloaded document.

For `serff_filing_get` with `download: true` (and with `zip: true` when it
falls back to links), `documents` contains the documents that have a link and
`failed_documents` identifies individual failures. Process every page
(`next_cursor`), continue with the successful documents, report failures, and
retry a failed document with `serff_filing_get` (document_ref) if needed. A failed
link is not a missing filing.

If the user explicitly wants one of those originals kept in an Evermont filing,
use `document_checkin` (serff_document_ref) with its `document_ref` and the target
`filing_id`. This is a separate write operation; corpus search and download
never mutate a filing. The imported original is reference material, not
regulatory authority or a submission-ready artifact.

Use filing_ref and document_ref as identities. A tracking number is a searchable
alias and can be ambiguous. Results represent the current corpus view; historical
revisions are not exposed. Do not claim the corpus contains every SERFF filing.
Cite the tracking number, state, carrier, filing ID,
and document name when using a filing as precedent.

## Filings not yet in the index

A lookup by `tracking_number` or `serff_filing_id` with one `state` that finds
nothing may be fetched live from SERFF Filing Access and indexed; the answer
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
searches still work, and support can enable it. Other messages say what would qualify;
to keep a spelling the index corrected, call again with `check_serff_live: true`.
On `not_found`, `failed` or `not_attempted`, go through `check_inputs` (state,
line, company spelling, identifier format, dates) and try `suggestions.try_next`
or `live_retrieval.try_instead` before telling the user nothing exists.
`serff_filing_get` puts the same guidance in its not-found error. A `company_name`, `product_name` or
`line_of_business` search in one state with no `query` may instead list SERFF's
own filings as `live_retrieval.candidates`: they are leads, not indexed results;
to fetch a candidate, send its `fetch_with` to `serff_filings_search`. `truncated: true`
means SERFF matched more than the list shows, so narrow the search to see others.

## What the corpus covers

Public filings from 49 states and the District of Columbia, indexed by
their filing details. Florida is not in the corpus: it files through its own
IRFS system rather than SERFF, so say so instead of searching.
