---
name: evermont-automations
description: "Run recurring Evermont filing routines on a schedule you own: daily objection triage, weekly requirements digest, deadline watch. Use when someone asks to monitor, watch, or get a regular update on filings, objections, requirements, or deadlines."
---

# Evermont Recurring Routines

Evermont exposes the events; **your** agent runs on **your** schedule. Every
recipe is the same shape: call `filing_activity_list` with `view: "changes"`
for the window, then act on each event with the normal tools.

The change feed is deterministic and read-only. Read its `note` field: it
reports `filing_status_changed` from audited transitions with `refs.previous_status`,
`refs.status` and the recorded Person or Agent actor. Check `status_change_scan`:
unavailable or truncated means incomplete status coverage.
At `filings_scanned: 50`, status rows outside that filing scope are omitted even if `status_change_scan.truncated` is false.
Initializing-to-draft is omitted. Other state events describe the last update from record timestamps. Set `since` to the end of your
last run (or the 24h default); re-reading an event must not produce a second draft or message.

## Daily objection triage
Cadence: every weekday morning.

> Call `filing_activity_list` with `view: "changes"`, `types:
> ["objection_created", "objection_status_changed", "deadline_upcoming"]` and `since` set to 24
> hours ago. For each
> filing in the results call `objections_list`, and for a new letter that has
> not been ingested call `objection_letter_ingest`, then
> `objections_list` (objection_id). Follow the evermont-objection-response deadline
> rule: save only a stated response date via `filing_metadata_update` and
> `filing_context.objectionResponseDueDate`; preserve the earliest unresolved date.
> Never invent a date or assume a response period; ask if missing or ambiguous.
> Verify `deadline_upcoming` (`refs.date_field: objection_response_due`); flag past dates.
> Summarise what is open, what is newly due, and what
> needs a human decision. Do not draft or submit anything unless I ask.

## Weekly requirements digest
Cadence: Monday morning.

> Call `filing_activity_list` with `view: "changes"`, `types:
> ["requirement_blocked", "requirement_needs_review", "requirement_satisfied",
> "matrix_build_failed"]` and `since` set to 7 days ago. For each filing that appears, call
> `requirements_get` and report the blocked and needs_review rows with their
> open questions. Use `requirements_item_update` only to record a status or
> note I have explicitly approved.

## Deadline watch
Cadence: daily.

> Call `filing_activity_list` with `view: "changes"`, `types:
> ["deadline_upcoming"]` and `deadline_days: 14`. For each filing call `filing_get` (its `readiness`
> block), and list what is still outstanding for each deadline,
> soonest first.

## Creating the schedule

Evermont does not run these for you: give the quoted prompt to your client's
own scheduling feature. For example:

- **Claude Code**: a scheduled routine (`/schedule`) runs in the cloud with
  your claude.ai connectors only, so connect Evermont there; a local
  scheduled task in the desktop app's Code tab also sees the servers on your
  machine.
- **Claude Cowork**: a scheduled task (**Scheduled → New task**), which can
  use your connectors and installed plugins.
- **ChatGPT and the Codex app**: ask in a chat to create a scheduled task,
  with Evermont connected to that chat. The Codex CLI has no scheduler: run
  `codex exec` with the prompt from cron or CI.
- **Anything else**: your client's scheduling feature, or a non-interactive
  run of your agent from cron, CI or an internal scheduler.

Connect the `evermont` MCP server with your Evermont sign-in first.
Every call counts against your organization's monthly usage allowance,
so prefer a daily cadence over an hourly one unless a filing is actively moving.
