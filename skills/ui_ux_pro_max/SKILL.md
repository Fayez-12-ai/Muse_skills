# UI/UX Pro Max

Adapted for Muse from nextlevelbuilder/ui-ux-pro-max-skill (MIT), reviewed 2026-12-28. The upstream design database was not copied or installed. This skill carries the method only.

## Design before building

- Start from the product type, audience, and primary task. Pick one visual style direction and state it before building, instead of mixing styles.

- Build a small design system first. Fix the palette, type scale, spacing scale, radius, and shadow or glass treatment as named tokens, then reuse them everywhere.

- Choose color by role, not decoration. Keep one accent for actions, semantic colors for status, and check text contrast on every surface, including translucent glass over busy backgrounds.

- Design Arabic interfaces as RTL from the start. Mirror layout, navigation order, and directional icons, keep numbers and Latin terms readable, and test long Arabic labels for wrapping.

## Layout and interaction

- Give every screen one clear primary action. Group related controls, align to a grid, and keep touch targets at least 44px.

- Check card and box overlap, text wrapping, tab crowding, chart labels, and sticky bar show-through on mobile and desktop, light and dark, empty and populated states before delivery.

- Use motion to explain change, such as a sliding active pill or a spring sheet transition. Keep it short, respect reduced motion, and never animate layout in a way that shifts content under the reader.

- Cover empty, loading, error, and success states for every data view. An empty state names the next action the user can take.

## Verify

- Screenshot the result at phone and desktop widths and read the screenshots. Fix overlap and contrast problems found there before reporting the design done.

- Report which style direction and palette were chosen and why, in one or two lines, so the user can redirect taste early.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
