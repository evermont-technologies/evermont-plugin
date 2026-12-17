# Evermont

Evermont is an insurance regulatory filing desk for your AI agent. This plugin
connects Claude, Codex and ChatGPT to your Evermont account and adds skills
that teach the agent how to do filing work: search public SERFF filings, find
out what a state requires for a rate, rule or form filing, run versioned
actuarial calculations, draft and check filing documents, and prepare
responses to regulator objections. Evermont prepares and drafts; people at
your company review, approve and submit. It makes no decision about any
individual policyholder.

## What's included

- **The Evermont connector**: one remote MCP connection to `https://api.evermont.ai/mcp`. You sign
  in with your Evermont account (OAuth); the plugin itself holds no
  secrets.
- **Skills** that tell the agent which Evermont tools to use and in what
  order:
  - **evermont-filing-workflow**: the order of operations for a filing, from intake questions to a reviewer-ready set of deliverables.
  - **evermont-requirements**: what a state requires for a rate, rule or form filing, worked row by row.
  - **evermont-objection-response**: ingest a regulator's objection letter, gather cited evidence, and draft a response for human review.
  - **evermont-actuarial-calcs**: versioned ratemaking and reserving calculations that run on Evermont's servers.
  - **evermont-reviewer-packet**: the workpaper packet a signing actuary or compliance reviewer needs.
  - **evermont-drafting-qa**: regulator-ready filing language and pre-submission QA, drafted by your agent from state instructions, comparable SERFF filings and your filing's own sources.
  - **evermont-editing-deliverables**: edit filing files with your own tools while Evermont keeps every version and who made it.
  - **evermont-requirements-review**: a review of the finished filing before it is sent: complete, consistent, and checked against what the state asked comparable filings.
  - **evermont-serff-corpus**: search, inspect and download public SERFF filings without changing your own.
  - **evermont-research**: cited regulatory research across state guidance, SERFF precedent and your own documents.
  - **evermont-automations**: recurring objection, requirements and deadline routines on a schedule you own.

## Before you start

You need an Evermont organization account. If your company does not have
one yet, contact us at https://evermont.ai/contact or hi@evermont.ai.

## Set up

Setup steps for Claude Code, Claude Cowork, claude.ai, Codex and ChatGPT
are at https://evermont.ai/docs. After adding Evermont to your agent, connect
it and sign in with your Evermont account.

## Check the connection

Ask your agent: *"Call evermont_whoami and confirm my Evermont connection."*

## Data and privacy

This plugin contains only Markdown skills and JSON manifests. It runs
no programs, hooks or scripts on your computer, and it connects to one
server, `https://api.evermont.ai/mcp`. When your agent calls an Evermont tool, the tool's inputs
(for example filing details, search terms, or a document you ask it to
upload) are sent over HTTPS to that server and handled under your
organization's Evermont account. Apart from connection details (proof of your
sign-in, your IP address and client software information), Evermont receives
only those inputs, not your conversation history.
Evermont uses the service providers named in its privacy policy to run the
service, and that policy says what reaches an AI provider. Results can include temporary links to public
SERFF documents or to your organization's own files. Evermont records each
tool call in your organization's usage history. See the privacy policy and
terms below.

## Links

- Documentation: https://evermont.ai/docs
- Privacy policy: https://evermont.ai/privacy
- Terms of service: https://evermont.ai/terms
- Support: https://evermont.ai/contact or hi@evermont.ai

## License

Proprietary to Evermont Inc. See [LICENSE](LICENSE) for the
terms under which you may use this plugin with the Evermont service.
