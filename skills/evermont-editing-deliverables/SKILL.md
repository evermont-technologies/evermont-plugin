---
name: evermont-editing-deliverables
description: "Create or change any file that belongs to an Evermont filing (Word, Excel, PDF, Markdown) so Evermont keeps every version and who made it. Use before you write, edit, fill, convert or replace a filing document, exhibit, form or note, and whenever a filing file may have been changed by a person since you last saw it."
---

# Editing filing deliverables

You make and change files with your own tools. Evermont keeps every version,
what changed in it, and who made it: you, or a person working outside you.
That record is the filing's audit trail, so it has to be right. One rule
makes it right:

**Check in before you touch a file, and again after.** Both calls are
`document_checkin`. Skipping the first one puts a person's edits under your
name. Skipping the second leaves your edit unrecorded.

## The loop, every time

1. **Find the file's record.** Look for `.evermont/<file name>.json` beside
   the file. It holds the `document_id`, the `filing_id`, the last `version`
   and its `sha256`. No such file: `filing_document_get` (list) for the filing and
   match by name. Not on the filing at all: this is a new file, go to
   "A new file".
2. **Check in before.** Hash the file as it is now and call
   `document_checkin` with `document_id`, `sha256` and `phase: "before"`.
   Read `status`:
   - `in_sync`: nothing changed since the last version. Edit.
   - `saved` with `label: "outside"`: someone changed the file since the last
     check-in, and Evermont has now kept their change as its own version.
     Tell the person what `changes` says before you edit over it.
   - `upload_needed`: the file is new to Evermont. PUT the file to
     `upload_url`, then repeat the same call.
   - `behind`: your copy is older than the filing's. Get the latest with
     `filing_document_get` (`download: true`), replace your copy, and start
     this step again. Never edit a copy that is behind.
3. **Edit** the file in place with your own tools. Keep its name. Make a copy
   only when the person asks for one.
4. **Check in after.** Hash the edited file and call `document_checkin` with
   `document_id`, the new `sha256`, `phase: "after"` and a one-line
   `change_note` saying what you changed and why. Follow `upload_url` if the
   answer gives one, then repeat the call.
5. **Save the sidecar.** Write the answer's `sidecar.content` to
   `sidecar.path`, so the next session starts from this version.
6. **Tell the person** the version number and what `changes` reports, with
   the document's link.

Do steps 2 and 4 once per file, around each round of edits, not once per
keystroke. Several files: finish the loop for one before starting the next.

## A new file

Make the file, then register it: `document_checkin` with `filing_id`, `name`
(with its extension), `sha256` and `role` (`"workspace"` for something you
produced, `"source"` for the person's data, `"template"` for a base copy).
Keep the returned `document_id` and save the sidecar. From then on it follows
the loop above.

## Hashing and sending the file

- If you can compute the file's SHA-256 hash, send only the hash first;
  Evermont asks for the file only when it has not seen those bytes.
- If you cannot hash the file and have no way to upload it: send a small file inline as
  `content_text` (text and Markdown) or `content_base64`, and leave `sha256`
  out. Evermont fingerprints what you send.
- A PDF made from a workbook or a Word file is its own document: check it in
  under its own name, and check a new export in over it after each change to
  the original.

## If something does not fit

- The answer names a different `filing_id` than you expected: stop and ask
  the person which filing the file belongs to.
- The file's bytes are not what its extension says: fix the file or its
  name; never rename text to `.docx`, `.xlsx` or `.pdf`.
- You edited before checking in: say so in the `change_note` ("checked in
  after editing; earlier outside changes may be included"), so the record
  does not claim more than you know.
- A hook message from Evermont names a file that changed: do what it says
  before anything else. It is this same loop, noticed for you.
