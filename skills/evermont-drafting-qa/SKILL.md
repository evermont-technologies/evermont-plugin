---
name: evermont-drafting-qa
description: "Produce regulator-ready filing language and run pre-submission QA with your own model and Evermont's filing, guidance, SERFF precedent, template, calculation and document tools: language alignment against filed precedents, SERFF filing descriptions, actuarial memos, form comparison, exhibit QA, redline checks. Use when drafting or reviewing any filing document."
---

# Evermont Drafting & QA

You draft and check the filing documents yourself. Evermont supplies the
facts and the files: the filing's requirement rows and sources, the state's
published filing instructions, public SERFF filings to align wording with,
official templates, deterministic calculations, and real Word, Excel and PDF
documents saved to the filing.

## Gather before you write

1. `evermont_whoami` — apply its `style_guide` to every regulator-facing
   document.
2. `filing_get` — state, line of business, filing type, effective date and
   carrier: the facts every document must agree on.
3. `requirements_get` — the rows this document must satisfy, with their
   `authority` and `satisfy_by`. Write to the rows, not from memory.
4. `filing_guidance_search`, then `filing_guidance_search` with a row's `content_item_id` — the state's
   published filing instructions, checklist items and templates for this
   line and filing type (`kind`: `instruction`, `requirement`, `template`).
5. `filing_documents_list`, `filing_document_get` and `documents_search` —
   the uploaded forms, manual pages, exhibits and prior filings, and the
   organization's own earlier wording. Read a source before quoting it.
6. `calculation_run` results — every figure in a narrative comes from a
   saved result or an uploaded source (evermont-actuarial-calcs skill).

## Align wording with filed precedents

1. `serff_filings_search` with `states` (always), `line_of_business`,
   `filing_type`, and `company_name`, `status` or `query` where they help —
   comparable public filings in the same state and line.
2. `serff_filing_get` with a result's `filing_ref` — its document inventory;
   pick the filing description, memorandum, form or letter to compare with.
3. `serff_document_download` with `download: true` — a temporary link to
   that original, to fetch and read before relying on it. Without
   `download: true` it returns only a preview link for the user.

A precedent shows how another filing was worded in that state. It is an
example, not regulatory authority, and it may be out of date: match its
structure, terms and level of detail, but write from this filing's facts and
never copy another carrier's text or figures into a deliverable without
review. Cite its SERFF tracking number when a reviewer should see the
comparison. `filing_serff_reference_add` keeps one original with the filing
as labelled reference material, only when the filer asks.

## Deliverables

- **SERFF filing description**: purpose, scope, rate impact, effective dates
  and the attachments it refers to, each checked against `filing_get`, the
  requirement rows and the state's instructions.
- **Actuarial memorandum**: the narrative over the `calculation_run` chain,
  with each selection and its alternatives (evermont-reviewer-packet skill).
- **Cover letter or transmittal**: check `templates_list` first; a listed
  official form is filled with `templates_list` (`template_id`) then `document_fill`, never
  rebuilt as a lookalike.
- **Form comparison**: read the current and proposed forms with
  `filing_document_get` and tabulate added, removed and changed provisions
  with page references. Bracketed or variable text needs a statement of
  variability.
- **Rule filing**: the same comparison for current and proposed manual pages,
  with rate-impact notes.

## QA before the packet

Write each check down with its result; never imply a check ran.

- Exhibit QA: the exhibits, rate pages, memorandum, filing description and
  cover letter quote the same figures, rate impact and effective dates as the
  saved `calculation_run` results.
- Redline check: the redline and the clean copy both match the proposed
  form, and form numbers and edition dates agree across the forms, the form
  schedule and the filing description.
- Requirements crosswalk: every applicable `requirements_get` row has a
  deliverable in `filing_documents_list`; check public and confidential
  copies separately where the state allows confidential treatment.
- Save the checklist with `document_create` (`content_text`), then propose each finished
  deliverable on its row with `requirements_item_update`
  (`evidence_document_id`). A person certifies the row.

## Saving and revising

- `document_create` — a real Word or Excel file on the filing; set
  `also_pdf` to save a matching PDF beside it.
- `document_edit` — revise an existing Word document by find-and-replace;
  read it first and quote it exactly. It saves over the document; pass
  `output_name` only for a separate copy.
- `document_create` with only `pdf_of_document_id` — a PDF copy of a Word or
  Excel document already on the filing.
- `document_create` with `content_text` — markdown or plain-text notes and checklists, never
  text named as `.docx`, `.xlsx` or `.pdf`.

## Deterministic regulatory checks

Run these with `capabilities_list` (`capability_id`) then `calculation_run`, like any
calculation; the result and its quality checks go in the packet.

- `readability-certification` — Calculate readability metrics (Flesch-Kincaid grade and related scores) for policy form text using heuristic syllable counts; compare with a supplied target grade. State-specific rules, exclusions and a human certification are outside this calculation.

For DOI/SERFF objection letters, use the evermont-objection-response skill.

## Ground rules

- Never invent requirements, citations, figures or form numbers: every
  statement traces to a requirement row, a source document, a calculation
  result or a cited authority.
- Drafts and checks are support for qualified human review, never final work
  or legal or actuarial advice, and never proof of regulatory approval.
