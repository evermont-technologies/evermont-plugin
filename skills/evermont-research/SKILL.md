---
name: evermont-research
description: "Research markets and insurance regulation with citable sources: compare competitors' rate changes, check supporting pages, read public SERFF filings, and check state DOI guidance and statutes. Never creates or changes an Evermont filing."
---

# Evermont Market and Regulatory Research

Use the Evermont tools for market and regulatory questions. Each tool
describes its own arguments and results.

1. Ask which decision, period, states and programs matter, and compare like
   coverage on the same basis.
2. Find filings with `serff_filings_search` (always pass `states`), then read
   one with `serff_filing_get` and its pages before saying what a document
   says. An empty result is exact: try its suggestions before saying that
   nothing was found.
3. For what a state requires or allows, use `filing_guidance_search` and open
   the cited authority; check anything newer against the department's official
   site. Never answer a state-specific regulatory question from memory. A prior
   filing shows another carrier's approach, not what is required now.
4. Cite each material figure by document, page, unit and period. Keep
   reported, calculated and estimated figures apart, and a requested change
   apart from an approved one.
5. Say what you searched and when, and leave gaps open.

To report a problem to Evermont, use `feedback_submit` once the person has
agreed to the exact text.
