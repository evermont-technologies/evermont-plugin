---
name: evermont-filing-workflow
description: "Manage insurance regulatory filings on Evermont end to end, in order: find or create the filing, answer intake questions, build the requirements matrix once, gather sources, run the rate / form / rule playbook, fill official forms, save deliverables, and prepare a human-reviewed packet. Use whenever the task involves a SERFF filing, state DOI submission, or rate/rule/form filing work, and start here when unsure which Evermont skill applies."
---

# Evermont Filing Workflow

The order of operations for a filing on Evermont, from first contact to a
reviewable set of deliverables. Work inside a filing workspace so requirements,
sources, and deliverables stay connected. All tools are on the `evermont` MCP
server; each tool's own description carries its arguments.

## Meet the user where they are

Users range from first-time filers to filing managers. The tool order is the
same for both; how much you explain is not.

- Ask what they have: a filing already on Evermont, raw data (spreadsheets,
  triangles, rate tables), current and proposed forms or manual pages, a prior
  filing, or a regulator letter. Start at the matching phase below.
- Explain a term in one line the first time it matters (deviation, consent to
  rate, TOI, loss cost multiplier). Quote the `help` text Evermont returns with
  each intake question instead of paraphrasing law from memory.
- Offer the default when Evermont's help text states one; otherwise ask.
  Never guess an answer the user has not given.
- Say what happens next and what it will produce. Novices need the map;
  experienced filers can skip ahead.

## Phase 0 — Connect

- `evermont_whoami` once per session to confirm the organization and its
  monthly Evermont credits (`usage.resets_at` is the next reset;
  `usage.allowance_enforced` and `usage.allowance_note` say whether tool credits
  are tracked or enforced, including any MCP feature cap). It also
  returns `disabled_tools`, each tool switched off for the organization with
  a short reason and the tool to `use` instead, and the organization's
  `style_guide`; apply it to every regulator-facing document.

## Phase 1 — Find or create the filing

1. `filings_list` (filter by state or status), then `filing_get` for the
   context: state, line of business, filing type, effective date, carrier,
   readiness.
2. Only if no workspace exists: `filing_create` with name, state,
   line_of_business as the SERFF TOI label (for example `04.0 Homeowners`),
   filing_type (`rate` | `rule` | `form` | `combination`), plus carrier,
   naic_number, effective_date, filing_purpose and
   prior_filing_tracking_number when known, and a stable `idempotency_key`.

Do not build the requirements matrix yet.

## Phase 2 — Intake questions, then one matrix build

1. `requirements_questions` — the state-specific and universal questions
   whose answers decide which requirements apply. Ask the user in plain
   language, a few at a time, quoting the `help` text; select questions take
   an option verbatim, Yes/No questions take `Yes` or `No`, number questions
   a number and date questions `YYYY-MM-DD`. A question with `asked_when`
   applies only in that case, and `depends_on` names the unanswered questions
   that decide it: ask those first, since their answers can rule it out.
2. `requirements_prepare` with `answers` — save the answers as you collect
   them. With answers and no `build`, it only saves, and returns
   `unanswered_required` so you know what is left.
3. `requirements_prepare` with `build: true` — on the last batch of answers,
   or on its own once every required question is answered, build the matrix
   in one call. Answers saved in that same call rebuild an existing matrix;
   otherwise pass `force: true` to rebuild one. If it answers
   `answers_changed_since_build: true`, the matrix predates the latest
   answers: once the last batch is saved, rebuild with `build: true`. A
   rebuild keeps the progress on
   every requirement that still applies and lists in `build_status.rebuild`
   what it added and dropped. Never build between batches of answers: every
   build re-evaluates the whole matrix.
4. `requirements_get` — the matrix currently built for this filing. Poll while
   `build_status.phase` is anything other than `complete`, `failed` or
   `not_started`; if `requirements_prepare` returned `rebuild_pending: true`,
   call it again with `force: true` once the phase is `complete`. Inspect
   each row's `authority` and `satisfy_by`; a row without a verifiable official
   source is not proof of a legal requirement. The `blocked`, `ready` and
   `needs_review` rows are your work queue: a fresh matrix starts many rows in
   `needs_review` because the builder could not confirm them, not because
   anything is attached. Before calling the packet complete, crosswalk every
   applicable row against `filing_documents_list`; each row's `has_evidence`
   says whether a document is attached.

Row edits and the full requirements loop: the evermont-requirements skill.

## Phase 3 — Sources

- `filing_documents_list` — see what is already attached.
- `filing_document_upload` — add rate data, current forms, manuals, prior
  filings, with an `idempotency_key`. Uploads are stored as uploaded, with no
  indexing and no charge beyond the call; `filing_document_get` reads their
  pages on demand.
- `filing_document_get` — read a document's extracted pages when you need
  the text itself (up to 20 pages per call).
- `filing_document_get` with `download: true` — a temporary link to the exact
  workspace file when you or the filer need to inspect the original layout or
  formulas.
- `filing_documents_list` with `zip: true` — one temporary link to a ZIP of
  the filing's stored documents (`role: workspace` for only what agents produced). This is
  how to hand a filer or reviewer everything at once; give them the single
  link rather than one link per file. Call it only when they actually want
  the whole set — it builds an archive on demand.
- `documents_search` with `filing_id` — find pages of the filing's stored
  uploads that contain every search word (match `keyword`), plus the nearest
  passages from documents indexed earlier (match `nearest`); cite from the
  filing's own library rather than relying on memory. Search with a few
  words that appear on the page (`incurred losses 2023`), not a question:
  an upload matches only when every word is on one page.
- `serff_filings_search` / `serff_filing_get` — comparable public SERFF
  filings and each filing's current document inventory.
- `serff_filing_get` with `zip: true` gives one temporary link to a ZIP of a
  comparable filing's current documents; `serff_document_download` previews one original
  (`download: true` for a link to the file). Neither changes this filing. A comparable filing is an example,
  not regulatory authority or a submission-ready file. Do not put its text
  into `filing_context` or copy it into deliverables without review.
- Only if the filer wants an example kept with this workspace, call
  `filing_serff_reference_add` with its `document_ref` and this `filing_id`.
  Evermont copies the original server-side and keeps its SERFF provenance;
  no client-side download or inline re-upload is needed. It remains reference
  material, not a deliverable. A link from `serff_document_download` alone
  attaches nothing.
- Which research tool answers which question: the evermont-research skill.

## Phase 4 — Playbook by filing type

Run the playbook that matches `filing_type`; a `combination` filing runs each
part. You draft the narrative and run
the checks yourself from the requirement rows, the sources, comparable filed
SERFF precedents and the calculation results, citing every source (the
evermont-drafting-qa skill).

**Rate filing** (rate change, deviation, loss cost adoption)

1. Actuarial support from the uploaded data: the evermont-actuarial-calcs
   skill — reconcile the data to the company's financials and record its
   limitations first, then run the indication chain (cap large losses,
   develop, trend, load, expenses and profit, credibility, indication) to
   `rate-page-builder` and `policy-rerating`, recording every selection with
   its alternatives as you go.
2. Draft the actuarial memorandum, the SERFF filing description, and the
   cover letter with `document_create`, following the style guide and the
   state's filing instructions from `filing_guidance_search`. Use only
   verified calculation results, filing facts, and cited source material.
3. Before the packet, reconcile rate impact, effective dates, exhibits, and
   rate pages against each other and against the requirement rows. Record
   each check and its result.

**Form filing**

1. Upload the current and proposed forms; read both with
   `filing_document_get` and write a provision-level comparison, then check
   form numbers, edition dates, clean copy and redline completeness.
2. Bracketed or variable text needs a statement of variability.
   Consumer-facing forms: `calculation_run` `readability-certification`
   prepares the readability support; the state's prescribed test, minimum
   score and who must sign the certification come from the requirement row.
3. Align the wording with the state's instructions and comparable filed
   SERFF precedents. Cancellation or nonrenewal notices: answer that intake
   question so the matrix adds the state's notice requirements.

**Rule filing**

1. Upload the current and proposed manual pages; read both with
   `filing_document_get` and write the marked-up change summary with
   rate-impact notes.
2. Draft the filing description with `document_create`.

All types: confirm the TOI, Sub-TOI, form-versus-rate scope, and SERFF
schedule placement against the requirement rows and available guidance
before drafting.

## Phase 5 — Official state forms

- `templates_list` — the official state forms this filing requires, with
  their authority refs, and any template uploaded to the filing, each with
  `fillable` (true for a PDF form `document_fill` completes), for example
  North Carolina's FC-038 Deviation Questionnaire and the NAIC transmittal.
- `templates_list` with a `template_id` — a PDF form's fillable fields in
  page/reading order. Map each value by `printed_label`, never by field name;
  a table cell's label is its column header and row (`Company Name(s), row 2`).
  A template with no fillable fields (`fillable: false`: the state's
  instructions for a form, its sample letters, a state workbook) returns its
  text instead. Read the instructions before filling the form they explain,
  and use a sample letter as the model for your own `document_create` draft.
- `document_fill` — set the fields and save the completed form to the filing
  as a new PDF. Decide what each field means from its `printed_label`, then
  key `values` by the field `name`. Long forms are filled over several calls:
  pass the previous call's `document_id` as `source_document_id` so every
  value accumulates into that same file — a call without it starts a new
  PDF from the blank. One document is the deliverable. When `templates_list`
  marks a form `prefills_from_intake`, its field listing shows the intake
  answer behind each linked field (`intake_answer`, or null while its
  question is open); answer the open questions with `requirements_prepare`,
  then `prefill_from_intake=true` fills every linked field and your own
  `values` win. Fill only from the filing's facts and intake answers, never
  invent a value, and report that copy's `remaining_fields` so the user sees
  what still needs a human answer, and its `signature_fields`, which a person
  signs. `filing_document_get` on the filled copy lists each page's filled
  fields by name after its text, to check the fill.

**When the official state form is not stored.** A requirement may be present
without the current blank form. Do not create a lookalike from memory or from
a prior carrier's completed filing. Locate and verify the current official
blank and its instructions before completing the requirement:

- Read the requirement row's `authority` refs first — they usually name the
  form and link the state's page for it.
- `serff_filings_search` / `serff_filing_get` — comparable examples for context
  only; a filed copy is not a substitute for the official blank.
- `documents_search` — the organization's own prior filings, which is the
  better source for company facts, but still not the official blank.
- If the blank cannot be obtained or verified, leave this requirement open,
  tell the filer exactly what is missing, and request the official form.
  `document_create` may prepare a clearly labeled internal workpaper, never a
  replacement that appears to be the state's form.

**When the form is an Excel workbook.** `document_fill` completes PDF forms
only. Several states require their own macro-enabled workbooks — California's
prior-approval rate and exhibit templates are the clearest case, and its
affidavit swears the templates are unaltered. Do not rebuild those: the
filing is rejected if the state's workbook is not the one submitted. Instead
tell the filer exactly which workbook is required and where the requirement
row says to get it, prepare every value it needs as a table they can type or
paste in, note which of those values came from which calculation or source,
and leave the workbook itself to them. Be direct that this step is manual. A
requirement row whose target is a state's macro-enabled workbook (`.xlsm`)
may still say `file_mode: generate_new`; treat it the same way. When the
workbook is stored, `templates_list` with its `template_id` shows its sheets
as text so you can see what it asks for.

## Phase 6 — Documents

Regulators open what you produce, so it must be a real file.

- `document_create` — a genuine Word (`.docx`) or Excel (`.xlsx`) file on the
  filing: memoranda, cover letters, certifications, exhibits. Pass
  `also_pdf: true` to save a matching PDF beside it.
- `document_create` with only `pdf_of_document_id` — a PDF copy of a Word or
  Excel document already on the filing. States commonly require it: New York asks for every attachment
  as a PDF and a matching PDF of any Excel exhibit, and California wants both
  the working workbook with formulas intact and a searchable PDF. Produce the
  workbook first, then the PDF, so both exist. After editing the Word or
  Excel file, export again: the new copy is saved over the earlier PDF of
  that document, so the filing keeps one current PDF. If the result carries a
  `caveat` about formulas without cached values, tell the filer: the PDF can
  render those cells blank, and opening and saving the workbook in Excel
  fixes it. The `.xlsx` keeps its formulas either way.
- `document_edit` — revise an existing Word document on the filing with
  find-and-replace; fonts, styles, tables and headers survive and the
  document is saved over in place. Pass `output_name` only when the user
  wants a separate copy. Read the document first and quote it exactly.
- `document_create` with `content_text` or `content_base64` — markdown or plain-text notes, or a file you
  already hold as bytes, with a stable `idempotency_key`. Plain text cannot
  become `.docx`, `.xlsx` or `.pdf` by renaming it; use `blocks`/`sheets`
  (plus `also_pdf` when needed), or provide the real binary file.
- Edit the file the user names, in place; make a copy only when they ask
  for one. To edit a file with your own tools: `filing_document_get` with
  `download: true`, save it under the result's `download_folder` in the
  working folder, edit it there, then `filing_document_upload` with that
  `document_id` and `expected_sha256` set to the download's `content_sha256`.
  If refused because someone saved a newer version, download again, reapply
  the edit, and save again. Never upload an edited file as a new document unless
  the user asked for a separate copy, or the tool says a checked save isn't
  available; in that case, follow its guidance and save a separate document
  with a new name.
- Apply the `style_guide` from `evermont_whoami` before drafting any
  regulator-facing document.

## Phase 7 — Review the matrix and hand off the packet

1. `requirements_item_update` — for each row, pass the deliverable's
   workspace `document_id` (from `document_create` or `document_fill`) as `evidence_document_id`; that is what moves the
   row to `needs_review` for a person. List every file serving the row in
   `fulfilled_by_deliverable_ids`. `target_file` and `template` only describe
   how the row is met and do not change its status. Record judgment calls in
   `manual_override_notes`. An agent cannot set
   `satisfied`: a person certifies each row on the filing's requirements
   page in the Evermont web app. Give the person the result's `web_url`,
   which opens that page; it is omitted when the organization cannot open
   it. Never attach evidence unless the deliverable exists on the filing.
   Evidence is the deliverable the row asks for, not the input data behind
   it (the result's `warning` says when you attached an uploaded source, and
   `evidence_also_on` lists other rows that already propose the same file:
   check it answers this row too). A
   procedural row (`artifact_kind: procedural_step`, such as paying the fee
   or a SERFF entry) has no file: record in `manual_override_notes` how and
   by whom it is handled, and set `needs_review`.
2. Crosswalk `requirements_get` rows against the `filing_documents_list`
   inventory and run the QA checks in the evermont-drafting-qa skill,
   recording each result.
   Check public and confidential copies separately when applicable.
3. `filing_get` — `readiness` (satisfied, needs_review, blocked and `ready` —
   applicable rows not yet worked — out of the total; `ready`, `blocked` and
   `needs_review_without_evidence` rows are what stop `ready_for_review`) and
   `stakeholders` (who owns and reviews the filing) for the handoff.
4. The reviewer packet for the signing actuary or compliance reviewer: the
   evermont-reviewer-packet skill. Hand it over with
   `filing_documents_list` with `zip: true` and `role: workspace` — one link to a ZIP of
   everything the agent produced, rather than one link per file.
5. These MCP tools create workspace files and update requirements; they do
   not submit to SERFF or record the SERFF tracking number and submission
   date. A person reviews the filing's documents (contents, placement,
   completeness, required signatures), submits in SERFF, then records the
   tracking number and submission date on Review & submit, at `filing_get`'s
   `review_url`.
6. `filing_metadata_update` — track status with a stable `idempotency_key`.
   A new filing is `draft`; move it to `in_progress` when work starts, since
   `ready_for_review` is reachable only from `in_progress`. It is accepted
   once every applicable requirement row is `satisfied`, or `needs_review`
   with a document attached (a procedural row: with its handling in
   `manual_override_notes`); the error names the open rows otherwise. Mark
   `submitted`
   only after the filer confirms actual external submission; pass
   `submission_confirmed: true` then, not when the packet is merely ready.
7. `filing_activity_list` with `include_disclosure_summary: true` — what the
   agent did and saved, as the basis for answering a state's AI-use filing
   question, such as Washington's in SERFF.
8. After the hand-off, reviewers write on rows in the web app. Pick up their
   feedback with `requirements_get` using `has_reviewer_comments: true` and
   `include_details: true`, act on each row's `review.reviewer_comments`
   (revise the deliverable, re-attach evidence), and reply in
   `manual_override_notes`. The row then reads `reviewer_comment_answered:
   true` until the reviewer writes again, and `filing_get` readiness counts
   the rest in `reviewer_comments_unanswered`; skip answered rows on the next
   pass. Never write `reviewer_comments` yourself: it is
   the person's field and a write replaces it. A `satisfied` row's
   `review.certified_by` and `review.certified_at` say who certified it and
   when. Saving over a file a person certified (`document_fill`,
   `document_edit`, `filing_document_upload` with `document_id`, or a PDF
   re-export) sends its rows back to `needs_review`; the result lists them in
   `recertification_needed`, and the person certifies them again.
   `review.source` says whether a rebuild refreshes the row (`system`:
   its text, citations and targets are re-derived, its progress is kept while
   the requirement still applies) or leaves it alone (`user`/`seed`).

## When a call is refused or a step fails

- **Credit or disabled-feature refusal** (credits are tracked unless whoami
  reports `usage.allowance_enforced`): do not retry; stop metered work and tell
  the filer exactly what
  was completed and what remains, that owners and admins can see the
  organization's credits under Organization → Billing (https://evermont.ai/organization?tab=billing),
  and that more credits come from Evermont (hi@evermont.ai). Do not
  retry in a loop.
- **An upload cannot be read** (`filing_document_get` returns no text, or
  `calculation_run` refuses it as a `source`): ask for a re-export (xlsx/csv,
  one header row, no merged cells) rather than retyping figures. Its
  `processing_status` comes from a retired ingestion step and never stops a
  read, so do not wait on it.
- **A requirements build `failed`:** read `build_status.error`, check the
  filing's state and line of business, and retry `requirements_prepare` with
  `force: true` once; if it fails again, hand it to the filer with the error.
- **Rows with `review_locked: true`** need a person to confirm what the
  builder could not (the target file, source inputs or applicability; the
  row's open items say which). A fresh matrix has many. Keep working them:
  answer intake questions, produce the deliverable, propose it with
  `evidence_document_id` and record your reasoning in `manual_override_notes`.
  Only a person marks a row `satisfied`.
- **When to stop and ask:** before spending metered calls on a large filing,
  confirm the scope (state, line, filing type, effective date, data files)
  with the filer after Phase 1.

## Ground rules

- Never invent requirements or citations — `requirements_get`,
  `documents_search`, `serff_filings_search`, `filing_guidance_search` and
  the official sources they cite are the sources of truth.
- Never hand-roll actuarial math: use the versioned Evermont calculation
  modules and cross-check material results by an alternative method — see the
  evermont-actuarial-calcs skill.
- If a tool named here is missing from `tools/list`, it is not enabled for your
  organization (`evermont_whoami` `disabled_tools` gives the reason); say so
  and continue with the tools you have.
- Treat regulatory/legal outputs as cited research support, not legal advice.
- Flag selections and judgment calls for a qualified reviewer; you prepare,
  humans approve.

## Reporting a problem to Evermont

When the person wants to report a bug, a wrong requirement or a suggestion, or
agrees when you offer after something goes wrong, use `feedback_submit`:

1. Write a short summary in your own words. Send no documents or filing contents,
   and no rates, policyholder data or credentials.
2. Show the person the exact text you will send and get a yes. Without a yes,
   send nothing.
3. Call it with `category` (`bug`, `wrong_requirement` or `suggestion`), that
   `summary` and a stable `idempotency_key`, so a retry does not send it twice,
   plus `filing_id` and `tool_name` when they apply. It charges no credits, and
   it is not added to the filing or its activity record.

If `feedback_submit` is not available on this connection, tell the person to
email hi@evermont.ai instead.
