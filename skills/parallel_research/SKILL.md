# Parallel Research

Adapted for Muse on 2026-12-28 from the Parallel MCP concept, a hosted web search and fetch service by Parallel. No external server was connected during installation. The method below uses Muse built-in tools and reaches the same outcome.

## Research many sources at once

- Split the question into independent sub-questions with one shared output shape, such as claim, evidence, source URL, and date.

- Run independent `browser.search` queries in parallel, then read the strongest sources with `browser.open` in parallel batches. Read up to about 20 pages for a broad question and stop when new sources stop changing the answer.

- Delegate independent chunks to subagents when the set is large, each returning the shared shape, then synthesize centrally and resolve conflicts by source quality and recency.

- Keep competitor and market research grounded. Separate what a source states from inference, and date every price, ranking, or availability claim.

## Optional external service

- Connect the hosted Parallel service only through the custom connector flow with the user's approval, using credentials the user enters on the secure capture page. Never ask for an API key in chat and never invent one.

- Send only public research queries to an external search service. Keep personal, company-internal, and credential-bearing material out of queries.

## Present

- Lead with the synthesized answer, then the evidence table with source links. Name anything that could not be verified.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
