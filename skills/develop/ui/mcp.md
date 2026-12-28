# UI Source: MCP

## Figma or design MCP source

Use this route when the spec or a direct user answer says to pull the design from Figma or another connected design MCP. A connected MCP alone is not a design source.

1. **Open exactly what was recorded**: the file, the frames, the assets. A frame is missing, renamed, or clearly differs from what the spec describes → show it and ask.
2. **No MCP connected, or no access**: say so, ask the engineer to connect it or pick another source. Do not silently switch to generated design.
3. **Read the real design**: tokens, spacing, components, states, named frames per width and theme, asset references. Use real values from the design source, not invented approximations.
4. **Check for conflicts before writing.** The project already has tokens → map the design's values onto them and keep their names. A value that differs → list it and offer `update` / `extend` / `skip`.
5. **Write each thing in its place**: token VALUES into the project's styling/theme system, the single source of truth. Into `design.md` (schema: `ui/generate.md` B2) the direction, `source: figma:<file and frames>`, the asset references, and the pointer to where the tokens live, never a copy of the values.

Then show a short summary, confirm the key tokens/source, and continue to `ui/implementation.md`. The frames settle the composition: build it, don't add to it.
