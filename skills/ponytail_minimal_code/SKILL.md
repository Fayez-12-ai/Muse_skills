# Ponytail Minimal Code

Adapted for Muse from DietrichGebert/ponytail (MIT), reviewed 2026-12-28. Method only, no upstream files copied.

## The ladder

- Read the code the change touches and trace the real flow before writing anything. Laziness applies to the solution, never to understanding the problem.

- Stop at the first rung that holds. Skip code that does not need to exist, reuse what the codebase already has, prefer the standard library, then a native platform feature, then an already installed dependency.

- Write one readable line when one line does the job. Only then write the minimum code that works.

- Match intensity to the request. Lite builds what was asked and names the simpler alternative in one line. Full applies the ladder strictly. Ultra challenges whether the work should exist at all.

## Never cut

- Keep input validation at trust boundaries, error handling that prevents data loss, security checks, accessibility, and anything the user explicitly asked for.

- Prefer a small diff over a clever rewrite. Do not add abstractions, configuration, or dependencies for speculative future needs.

## Review for bloat

- Review a diff by hunting over-engineering only. Flag unneeded dependencies, reinvented standard library functions, dead flexibility, and wrappers that add no behavior.

- Report the simpler replacement for each finding with its line count, and leave correctness review to its own pass.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
