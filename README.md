# Evermont

Evermont gives insurers, MGAs and other insurance professionals the evidence
behind pricing, product and underwriting decisions. Use it in Claude, Codex and
ChatGPT to compare competitors' rate changes and filed rates, watch new filings
in the states and lines you care about, and check every figure against its
source page. Evermont makes no decision about any individual policyholder.

## What's included

- **The Evermont connector**: one remote MCP connection to Evermont's server. You sign
  in with your Evermont account (OAuth); the plugin itself stores nothing.
- **Skills** that tell the agent which Evermont tools to use and in what
  order:
  - **evermont-research**: market and regulatory questions answered from filings and state guidance, with sources: compare rate changes, check supporting pages and open public SERFF filings.
  - **evermont-monitoring**: a regular watch on competitors' filings: weekly review, big rate moves, monthly summary.

## Before you start

You need an Evermont organization account. If your company does not have
one yet, contact Evermont through the support page on this listing.

## Check the connection

Ask your agent: *"Which Evermont account am I using, and how much of my monthly allowance have I used?"*

Try these:

- **Compare the market.** "Compare two recent NC homeowners rate filings in SERFF. Show each requested change and link to its supporting page."
  Open the cited page to check the figure. Ask which sources were missing.
- **Compare filed rates.** "Compare the base rates and age factors three Pennsylvania pet insurers filed for dogs, with a link to each rate page."
  Check each factor against the linked rate page before comparing
  premiums.

## Data and privacy

This plugin contains only Markdown skills and JSON manifests. It runs
no programs or scripts on your computer, and it connects to one
server, Evermont's. When your agent calls an Evermont tool, the tool's inputs
(for example search terms, companies, states and lines) are sent over HTTPS to that server and handled under your
organization's Evermont account. Apart from connection details (proof of your
sign-in, your IP address and client software information), Evermont receives
only those inputs, not your conversation history.
Evermont uses the service providers named in its privacy policy to run the
service, and that policy says what reaches an AI provider. Results can include temporary links to public
SERFF documents. Evermont records each
tool call in your organization's usage history. The privacy policy and terms are on this listing.

## License

Proprietary to Evermont Inc. See the LICENSE file for the
terms under which you may use this plugin with the Evermont service.
