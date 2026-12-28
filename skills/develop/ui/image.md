# UI Source: image

## Path A: Pixel-perfect from image

The image is in the conversation, at the repo path, or at the URL that was recorded. Open that one and look at it. It can't be opened → *The recorded source can't be opened* in `ui-guide.md` Step 0. Replicate it faithfully: the image is both the look and the composition, so match it, and do NOT embellish beyond it. The maximalist mandate is for the no-source path; here, fidelity to the reference governs. Tokenize what you see (values into the styling/theme system, character into `design.md`), and derive the responsive and accessible behavior a single screenshot cannot show (Phases 3 and 5). If the reference itself is a minimal screen, replicate it as given and note in the report that it is minimal.

### A0: Multiple images?

If more than one image, identify what each represents before analysis:
- **Same UI at different widths** → responsive breakpoints: extract layout changes per width, feed Phase 3
- **Same UI in different states** → default/hover/active/error: extract the visual diff per state, feed Phase 4
- **One light + one dark** → light values from the light image, dark values from the dark

Then run A1 on the primary (default/light) image.

### A1: Extract tokens from the image

Extract what is visible, never fabricate values. **Known** (written in the image or spec, or measured with a pixel tool) is exact. **Read by eye** is an estimate: make it as close as you can, snap it to the scale the rest suggests, and call it an estimate in `design.md` and the report.
- **Colors**: canvas, surface(s), ink, body, muted, accent, accent-pressed, border, semantic colors, each as a specific hex
- **Typography**: family name if recognizable, size scale anchored to body = 16px, weights, line-heights, letter-spacing
- **Spacing**: 4px base unit; pad, gap, section rhythm, max-width
- **Geometry**: radius per element type, border widths, shadows (`x y blur spread color/opacity`), gradients, backdrop blur
- **Motion**: infer from context; micro-interactions (~100ms), standard (~200ms), reveals (~350ms), easing character
- **Mode**: light or dark, contrast level, sharpness

### A2: Token file conflict check (before writing)

Find existing token files. Conflicts between current values and the image: stop, list them before writing. Offer: `update` / `extend` / `skip`.

### A3: Tokens to CSS, character to design.md

Write the extracted token VALUES into the project's styling/theme system, the single source of truth. Token names the project already has stay as they are; a new system uses `accent` (not `primary`) as the canonical accent name. Include dark values if the design has or implies a dark mode. Record the visual character in `design.md` (art direction, per `ui/generate.md` B2's schema): `source: image:<path or URL, or "chat">`, a character summary, and the pointer to where the tokens live. Do not dump the token values into `design.md`.

Then continue to `ui/implementation.md`.
