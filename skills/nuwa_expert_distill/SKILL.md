# Nuwa Expert Distill

Adapted for Muse from alchaincyf/nuwa-skill (MIT), reviewed 2026-12-28. Method only, no upstream files copied.

## Distill a way of thinking

- Gather primary material first, such as the expert's own writing, talks, interviews, and documented decisions. Prefer sources the expert produced over summaries about them.

- Extract mental models. Name each model, the situations it applies to, and the evidence it came from.

- Extract decision heuristics. Write each as a rule with its trigger, the action it favors, and a known exception.

- Capture expression style separately from substance, such as vocabulary, structure, and tone, so voice never substitutes for reasoning.

- State honest boundaries. List what the material does not cover, where sources conflict, and which parts are inference rather than documented fact.

## Save and use the model

- Save the result as a custom skill under `~/workspace/custom-skills/` when the user wants it reusable, with sources cited in the file. Keep personal data about private individuals out unless the user supplied it for that purpose.

- Apply the model to a new question by naming which heuristics fired and where the model runs out. Never present the output as the real person's own words or endorsement.

- Refresh the distillation when new primary material appears, and note the date and sources of each revision.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
