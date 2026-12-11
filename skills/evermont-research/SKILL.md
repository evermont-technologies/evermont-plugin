---
name: evermont-research
description: "Research insurance regulatory questions with current, citable sources: state DOI guidance, statutes, prior SERFF filings, and the organization's own documents. Use for questions about what a state requires or allows, and for finding authority and prior filings."
---

# Evermont Regulatory Research

Complementary sources — pick by question type, cite everything:

| Question | Tool |
|---|---|
| "What does the state currently require/allow?" | `filing_guidance_search` first, then verify anything newer against the department's official site |
| "What approved statute/regulation/bulletin reference do we already have?" | `filing_guidance_search` (`kind: regulatory_reference`), then again with a row's `content_item_id` |
| "How have other carriers handled this?" | `serff_filings_search` then `serff_filing_get`, then `serff_filing_get` (document_ref) with `download: true` to fetch and read the original |
| "Show me / open the actual document they filed" | `serff_filings_search` → `serff_filing_get` → `serff_filing_get` (document_ref) (a `view_url` preview for the user; no download, no filing mutation) |
| "Download / save the document they filed" | `serff_filing_get` (document_ref) with `download: true` (a temporary link to the original file) |
| "Get me / download the whole filing" | `serff_filings_search` → `serff_filing_get` with `zip: true` (one link to a ZIP of every current document, with a manifest) |
| "What are the DOI filing instructions or checklist items?" | `filing_guidance_search` (`kind: instruction` for published guidance or `requirement`), then again with a row's `content_item_id`; search the department's site on the web if none are published |
| "What do our own documents say?" | `documents_search` (org library; optional filing_id) |

## Finding a company's filings

Use `serff_filings_search` with `states` (always; about ten codes per call for a
countrywide question), `company_name` and, when known, `line_of_business`. It
searches filing metadata and returns one row per filing.
Use its `filing_ref` with `serff_filing_get` to inspect current document names.
`serff_filing_get` (document_ref) returns a preview link for the user; with
`download: true` it returns a temporary link to the original document. Read
the original before describing its contents.

## Reading in layers

The public corpus tools separate discovery from document delivery:

| Call | What comes back |
|---|---|
| `serff_filings_search` | one row per matching filing, with filing identity and metadata |
| `serff_filing_get` | one filing's current document inventory, paged: `document_ref` values and a `view_url` preview per document; with `download: true` also a temporary link per document |
| `serff_filing_get` (document_ref) | a `view_url` preview of one original document; with `download: true` also a temporary link to the file. Never copies it into a filing |
| `serff_filing_get` with `zip: true` | one temporary link to a ZIP of the filing's current documents, with a manifest (per-document links only as a fallback) |

Follow each tool's `next_cursor` as directed (`cursor` for a filing's
document inventory). Download links expire; save the files promptly or call
again for fresh links. One bad link does not block the others in a manifest.

If the original should become a reference on an Evermont filing, ask first,
then call `document_checkin` (serff_document_ref) with `filing_id` and `document_ref`.
That creates a provenance-labelled reference, not a submission artifact.

## What the SERFF search returns

- `serff_filings_search`: `results` holds only filings that satisfy every
  filter and every query word — it never substitutes something looser. When
  nothing does, `match_mode` is `no_match`, `results` is empty and
  `suggestions` says what to run instead (`try_next` entries are ready to run
  and already return at least one filing). Words are matched in the filing's
  own details; to check what documents say, open the filings and read them.
  The evermont-serff-corpus skill has the full
  rules for reading `suggestions`.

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
   `serff_filing_get` lists filenames, not their contents: download and read an
   original before claiming what it says.
5. Dates matter — check effective/disposition dates; flag anything that may
   be superseded, and say when you couldn't verify currency.

Never answer a state-specific regulatory question from memory when these
tools are available.
