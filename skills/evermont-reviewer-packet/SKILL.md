---
name: evermont-reviewer-packet
description: "Assemble the workpaper packet a qualified reviewer (consulting actuary, compliance lead) needs to verify and sign an Evermont filing without redoing the work: data lineage, every calculation with its settings and version, selections with alternatives, cross-checks, and open items. Use before handing a rate filing or actuarial analysis to a reviewer, or when asked what the actuary needs to see."
---

# Evermont Reviewer Packet

Evermont does not sign filings; it makes the work verifiable. The reviewer's
time is the expensive resource, so the packet exists to minimize it: every
number traces to a source, every selection shows the alternatives, and every
open item is listed.

## What goes in

The packet follows the state and line of business, not a fixed template.
What the reviewer must certify, which exhibits the state expects, and how
the numbers must be presented come from the filing's own `requirements_get`
rows, `filing_document_get` (forms=true), and `filing_guidance_search` for that state and
line — for example a North Carolina deviation carries an FC-038 actuarial
certification and per-component exception pages, while a loss cost adoption
carries the FC-112 exhibit set. Start from those, then cover:

1. Filing context — `filing_get`, the answered `requirements_get` (questions=true), and
   the `requirements_get` rows with their `authority` citations. State the
   intended purpose and users of the analysis and what it must not be used
   for (ASOP 41).
2. Data, reconciliation and reliance — `filing_document_get` (list) for every
   source document (id, name, role); the `source_used` block from
   each `calculation_run` result (document, sheet, row count,
   `content_sha256`); the reconciliation of the data's premium and loss
   totals to the company's financials with any difference explained; the
   data limitations (as-of date, exclusions, paid vs incurred, how LAE is
   included); and every reliance on work by others — cat-model output,
   reinsurance program, advisory loss costs, prior filings — with who
   supplied it (ASOP 23, ASOP 41).
3. Each calculation in chain order — module id, `settings_used`,
   `audit.catalog_version`, `audit.implementation_sha256`,
   `audit.input_sha256`, `audit.review_status`, the `quality_checks` and
   warnings verbatim, and the result. Keep the raw result JSON. The
   `rate-indication-exhibit` result is the indication exhibit itself: its
   `exhibit` rows, `totals`, `provisions`, `indication` and `steps` go in as
   they are, beside the `overall-rate-indication` aggregate that must agree.
4. Selections and judgment — each with the alternatives considered and the
   reason, taken from the user's stated choice and documented alternatives, and labelled as fact, calculation,
   assumption or judgment:
   - development factor averaging (`factor_selection_method`, `last_n`,
     `exclude_diagonals`) and the tail (`tail_factor` / `tail_method`);
   - large-loss threshold, excess procedure, and the catastrophe provision
     with its source;
   - loss trend (frequency, severity, pure premium; windows; `selected_trend`)
     and premium trend (`premium-trend`: fitted rate, `selected_source`,
     whether the exposure base is inflation-sensitive), with the trend period
     dates;
   - LAE treatment — the `lae_treatment` block from the indication modules
     (ALAE in losses or added; where ULAE sits);
   - credibility: method, standard, weight, and the complement with its
     method, inputs and formula from `credibility-complement`;
   - expense basis and the profit and contingency provision (computed beside
     selected);
   - target loss ratio, indicated change and selected change, with the bridge
     between them.
5. Changes since the prior filing — methods, data periods, thresholds or
   selections that differ from the last approved filing for this line and
   state, and why.
6. Cross-checks — the independent ones (alternative factor, tail and trend
   selections; a bridge from the prior indication; external benchmarks) and,
   labelled as a consistency check, `loss-cost-indication` beside
   `overall-rate-indication`.
7. Open items — unanswered intake questions, `blocked` and `needs_review`
   rows, `review_locked` rows still without a document (say what the
   builder could not confirm), and anything the reviewer must decide or
   sign.

## How to build it

- Build an Excel workbook with your own tools: one sheet per calculation step
  (inputs, settings, results), plus Data & Reconciliation, Selections,
  Changes Since Prior Filing and Open Items sheets, named and ordered the way
  the state's exhibits are; then a Word summary that indexes the workbook.
  Draft the summary only from the cited requirements, calculation results, and recorded selections. Write every derived figure as a live formula (a cell starting
  with `=`) referring to its inputs, so the reviewer can trace each number
  instead of trusting a pasted value; expect the PDF-rendering caveat for
  uncached formulas and tell the filer. Make the PDF copy the state files,
  and check the workbook, the summary and the PDF in with `document_checkin`.
- Save the raw calculation JSON with `document_checkin` (`content_text`) beside it (for example
  `reviewer-packet/loss-development.json`).
- `requirements_item_update` each row the packet satisfies: pass the
  workbook's `document_id` as `evidence_document_id` (this moves the row to
  `needs_review` for the reviewer) and list every file that serves the row in
  `fulfilled_by_deliverable_ids`. `target_file` alone only describes the
  row; it does not change its status.
- `filing_document_get` (list) with `zip: true` and `role: workspace` — one link to
  everything the agent produced, for the hand-off.
- `filing_activity_list` with `include_disclosure_summary: true` last, so
  the packet records what the agent did.

## Ground rules

- Every result is `computed_unreviewed` until a qualified human accepts it;
  say so on the packet cover, and that Evermont does not sign filings or
  predict regulator acceptance.
- A quality check is software evidence, never actuarial review or approval.
- Do not summarize away a warning; the reviewer decides what it means.
- Distinguish estimated, selected, booked, carried, opined, filed and
  regulator-accepted values wherever a number could be read as more than one.
