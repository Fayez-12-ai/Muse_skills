# Concat Video Editing

Adapted for Muse from jub0t/Concat (AGPL-3.0-or-later), reviewed 2026-12-28. Concat is a desktop and Android video editor application, so it was not installed on this machine. This skill delivers the same editing outcomes with local tools and notes the optional app route.

## Edit from a text brief

- Turn the brief into an edit list first. Name source clips, in and out points, order, titles, captions, music, and export size and format.

- Inspect source media with ffprobe through `muse.exec` before cutting. Confirm duration, resolution, frame rate, and audio streams from the files, not from memory.

- Cut and join with ffmpeg. Use stream copy for lossless trims when cuts land on keyframes, and re-encode with libx264, crf 18, and yuv420p when filters, titles, or frame-exact cuts change the picture.

- Add captions as a subtitle track or burned-in text per the brief. For Arabic captions, verify shaping and RTL order in an exported frame, since renderers differ.

- Normalize loudness across clips, fade music under speech, and keep the original files untouched. Write exports to a new file in `~/workspace/`.

## Verify the export

- Extract frames at the start, each cut point, and the end, and read them. Check titles, caption placement, black frames, and aspect ratio.

- Play-check duration and audio presence with ffprobe, and report the export path, size, resolution, and duration.

## Optional Concat app route

- Suggest the Concat app only when the user wants a visual timeline editor on their own device. The user installs it from the project's official releases. Never download or run installers on the user's behalf without explicit approval of the exact file.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
