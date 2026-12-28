# Video Prompt

Adapted for Muse from masonmosen/muse-video-prompt-skill (MIT), reviewed 2026-12-28. Method only, no upstream files copied.

## Write the six-part prompt

- State the duration first and keep one generation to one continuous scene. Split longer stories into scenes and stitch them after generation.

- Describe the character once and reuse the exact description in every scene, including age, clothing, and distinguishing details, so the character stays consistent.

- Describe the scene concretely. Name the place, time of day, key props, and what must not appear.

- Set the rhythm. Give the action beats in order with rough timing, one main action per beat, and a clear final frame.

- Direct the camera. Name shot size, angle, and movement, such as a slow push-in from a wide shot to a medium close-up, and say when the camera stays still.

- Specify sound. Name dialogue or narration language, music mood, and ambient sounds, or state silence explicitly.

## Generate and check

- Generate with the media video tool, then inspect frames from the result before delivering. Check character consistency, hands, text, routine realism, and every user correction from earlier scenes.

- Regenerate only the failed scene with one changed variable at a time. Keep a short log of prompt, result, and fix per scene.

- Assemble approved scenes in order, check transitions and audio levels, and deliver the full cut with its scene list.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
