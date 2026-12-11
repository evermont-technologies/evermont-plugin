---
name: evermont-requirements
description: "Determine what a US state requires for an insurance filing (forms, exhibits, supporting documents, SERFF schedules) using Evermont's requirements matrix, and work the matrix row by row. Use for questions like 'what does state X require for a rate filing' and whenever a filing's requirements need building, answering, or updating."
---

# State Filing Requirements

## Per-filing requirements (filing-specific work queue)

1. `filing_get` to confirm state / line of business / filing type.
2. `requirements_get` (questions=true) — the intake questions that decide which
   requirements apply (state-specific first, then universal), each with
   `help` text and the current answer. Ask the user in plain language, a few
   at a time, and quote the help text; never guess an answer.
3. `requirements_prepare` with `answers` (keys may be the question_id or the
   field name it sets; select questions take an option verbatim, Yes/No
   questions take `Yes` or `No`, numbers a number, dates `YYYY-MM-DD`; a bad
   batch saves nothing and the error names every bad key). Without `build` it
   only saves, and returns `unanswered_required`; keep collecting until that
   list is empty. Ask the questions a conditional one `depends_on` first.
4. `requirements_prepare` with `build: true` on the last batch of answers (or
   on its own once every required answer is in) — one call builds the matrix.
   Answers saved in the same call rebuild an existing matrix; otherwise pass
   `force: true` to rebuild. A rebuild keeps each requirement that still
   applies with its status, evidence, sign-off, comments and override notes,
   refreshes its text from the research, adds requirements that now apply,
   drops those that no longer do (`build_status.rebuild` lists them) and never
   touches rows added by hand. `answers_changed_since_build: true` means the
   matrix predates the latest answers. It waits up to
   `wait_seconds` and otherwise returns a build status to poll.
5. `requirements_get` — requirement rows with status (`ready`, `blocked`,
   `needs_review`, `satisfied`), available `authority` source refs,
   `satisfy_by` (target file / template / SERFF artifact), and open questions;
   `web_url` opens the filing's requirements page in the Evermont web app
   (omitted when the organization cannot open it).
   When reporting requirement statuses to the user, use the website labels:
   `ready` = "Open", `blocked` = "Blocked", `needs_review` = "Needs review",
   `satisfied` = "Satisfied". Open means work remains, not ready to submit.
   Keep the stored values in tool arguments and structured data.
   Poll `requirements_get` while a build is running, until
   `build_status.phase` is `complete` or `failed`; on `failed`, report the
   error and fix the filing context before retrying. When the matrix comes
   back with few rows, read `summary` and `dimensions` and state what the
   matrix covers; confirm nothing further applies with
   `filing_guidance_search`, verify that against the department's official site, and record that
   check on the filing. A row without
   a directly verifiable official source is not proof of a legal requirement.
   Use `filing_guidance_search` to investigate gaps, verify what you find against the department's
   official site, and keep unverified questions open for a qualified reviewer.
6. Work the matrix: resolve open questions from sources (`documents_search`)
   or by asking the user, and produce the artifacts each requirement needs
   with your own tools (an official PDF form filled from `filing_document_get` (forms=true), a
   Word or Excel deliverable), checking each one in with `document_checkin`.
7. `requirements_item_update` — edit a row the way a person does on the
   filing's requirements page, writing to the same record. Statuses: `ready`
   = applicable and not yet worked; `blocked` = waiting on an input;
   `needs_review` = a person must look: evidence was proposed, or the
   builder could not confirm the row's target file, source inputs or
   applicability (its open items say which; a fresh matrix has many, and
   they are still yours to work); `satisfied` =
   certified by a person in the web app (human-only; with `include_details`,
   `review.certified_by` and `review.certified_at` say who and when). To
   propose a deliverable as evidence pass its workspace `document_id` as
   `evidence_document_id` — that moves the row to `needs_review`; list every
   serving file in `fulfilled_by_deliverable_ids`. `target_file` / `template`
   only describe how the row is met. A procedural row has no file: record
   its handling in `manual_override_notes` instead; `ready_for_review` needs
   one or the other on every `needs_review` row. Record your reasoning in
   `manual_override_notes` (never in `reviewer_comments`, the person's
   field), and note `assumptions` and `open_items`. Identify the row by its `row_id` (or `requirement_id`) from
   `requirements_get`, pass a `note` saying why, and use a stable
   `idempotency_key`; omit `row_id` and supply `requirement` to create a custom
   row that survives rebuilds. Your edits show up on the requirements page
   immediately; give the person the result's `web_url` to review them when it
   is present. Never attach evidence to a row unless the deliverable
   actually exists on the filing. A rebuild keeps `manual_override_notes`
   but refreshes a system row's requirement text, targets and open items, so
   put human decisions in `manual_override_notes`.

## Ad-hoc / research questions

When there is no filing workspace:
- `filing_guidance_search`, then `filing_guidance_search` with a row's `content_item_id` — the state's published
  filing instructions, checklist requirements, templates, and cited statutes,
  regulations and bulletins for a state, line of business and filing type
  (`kind` narrows to one of those; `reference_type` to statute, regulation,
  bulletin, circular or guidance).
- The department's official site — verify current state DOI guidance newer than
  Evermont's research against it, and cite the page.
- `serff_filings_search` / `serff_filing_get` / `serff_filing_get` (document_ref) —
  find prior public SERFF filing documents and preview an original
  (`download: true` for a temporary link to the file) without changing an
  Evermont filing.

Always cite: requirement rows by requirement_id, web findings by URL,
precedents by SERFF tracking number. If sources conflict, present both and
flag for review.
