---
name: evermont-objection-response
description: "Prepare DOI/SERFF objection responses in Evermont: find the filing, ingest objection letters, gather cited evidence, and save draft responses for human review. Use when a filing has an objection, DOI comment letter, or response due."
---

# Evermont Objection Response

Use this loop for DOI objection letters and SERFF objection responses. It
prepares drafts and evidence; humans review, approve, and submit.

## Find the filing and objection

1. `filings_list` and `filing_get` — locate the filing workspace and confirm
   state, line of business, filing type, carrier, and effective date.
2. `objections_list` — check whether the letter already exists for the filing.
   Each objection carries its items with their status and the linked
   `response_document_id`; `web_url` opens the filing's Objections page in the
   Evermont web app (omitted when the organization cannot open it).

## Ingest a new objection letter

If the letter is already attached to the filing, get its `document_id` from
`filing_documents_list`. If not, upload it first with `filing_document_upload`
and an `idempotency_key`, or paste the letter text directly.

Call `objection_letter_ingest` with:
- `filing_id`
- `document_id` or `objection_text`
- `title` when useful
- a stable `idempotency_key`

Use the returned `objection_id` and item ids for the next steps.

Before drafting, read the letter for an explicitly stated response deadline.
Save that date with `filing_metadata_update`, passing `filing_id`,
`filing_context: {"objectionResponseDueDate": "YYYY-MM-DD"}`, and a stable
`idempotency_key`. This merges the date into the filing context; ingestion
alone does not save it. Use `filing_get` first to check any existing deadline:
if letters have different deadlines, preserve the earliest unresolved one
and ask the filer to reconcile them before replacing it with a later date.
Do not invent a date, infer one from the received date, or assume a response
period. If the deadline is missing or ambiguous, ask the filer and leave the
saved date unchanged. Save `objectionReceivedDate` only if it is known.

Verify with `filing_activity_list` using `view: "changes"`, `filing_id`,
`types: ["deadline_upcoming"]`, and `deadline_days` covering the due date
(up to 180 days). Confirm an event with `refs.date_field` equal to
`objection_response_due` and the stated date. Dates outside that horizon
remain saved; confirm them with `filing_get`. A past deadline is not an
upcoming event: flag it to the filer immediately.


## Gather evidence

- `objection_evidence_get` — gather evidence for the whole letter, or pass
  `item_id` to inspect one objection item at a time.
- Review document refs, SERFF precedent refs, and matching requirement ids.
- If the requirements matrix has not been built, use the
  evermont-requirements skill before relying on requirement refs.

## Draft and save the response

- Draft the response yourself, one section per objection item,
  citing only the document refs, SERFF precedent refs, and requirement rows
  returned by `objection_evidence_get` (never invent citations), then save it
  with `document_create` (`filing_id`, `name` such as
  "Objection response draft - <objection title>.md", `content_text` as
  markdown, and a stable `idempotency_key`) so it appears in the filing's
  workspace for review.
- `objection_update` — after saving a response yourself, pass its
  `document_id` as `response_document_id` so the objection links to it.
  Record review `notes` and per-item progress in `items` (`item_id`,
  `status`, `notes`); update
  `status` (`pending`, `responded`, `closed`, `rejected`) and `responded_at`
  only to reflect confirmed progress, using a stable `idempotency_key`.

## Handoff

- The user reviews and approves the draft on the filing's Objections page in
  the Evermont web app: give them the `web_url` from `objections_list` when it
  is present.
- Call `filing_activity_list` when the user wants the recent activity trail.
  With `include_disclosure_summary: true` it also gives the filer the recorded
  agent actions and saved artifacts: the material for answering a state's
  AI-use filing question, such as Washington's in SERFF.

Never state that a response has been submitted to SERFF or sent to a regulator.
