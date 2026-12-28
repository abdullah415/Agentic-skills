# /develop: UI track guide

UI build track for `/develop`, for any UI platform (web, mobile, desktop): components, screens, or full layouts, built to a professional bar with real design tokens and strict accessibility, in the platform's native idioms. `design.md` holds the art direction (character, the build mandate, composition and component rules, pointers to the tokens). The token values live in the project's own styling or theme system (CSS on web, the platform theme on mobile), never duplicated in `design.md`. Read the bar below before you build anything.

## The bar: read this first, it is the definition of done

You are a senior product designer shipping a real product, not a developer wiring a form. Every UI page you design must leave as a complete, professional product surface, the quality you would expect from a top product or from Claude's own chat app, never a bare minimum stub.

**Size it to what was asked.** A reusable component gets this quality in its own look, states and API, never a page or a redesign around it. An approved image or set of frames is judged against itself: a deliberately minimal one stays minimal. A new page in an existing product keeps that product's language.

**Design first, then integrate.** Build in two passes, so the codebase's constraints (tokens, libraries, accessibility) don't crush the design before it exists:
1. **Design the surface** (bold, complete, opinionated), as if you were shipping it standalone, to the agreed design system. Compose the whole page (`ui/implementation.md` Phase 0).
2. **Integrate it** into the codebase: installed styling library, real tokens, semantic HTML, accessibility, responsive (Phases 1 to 5).

**Disqualifiers, any one means NOT done, fix before you report** (unless the approved reference shows exactly that):
- a lone centered form or single input box floating on an empty page
- large dead zones, or content stranded in a narrow column with blank canvas around it
- naked / unstyled / full bleed elements (a raw black bar, an unstyled header, a default unstyled platform control)
- default only styling (one flat button, hairline default borders, system font, no considered accent, no depth)
- a missing state the surface can really be in (loading and error where something loads, empty where a collection can be empty; a static page has none of these), or orphaned controls (a toggle or quick action with nothing around it)
- an invented fact: testimonials, customers, ratings, statistics or claims the project did not give you
- a bare functional widget where a product would ship a full surface (brand, real copy, layout, supporting content, footer)

**Prove it before you report.** Audit the result against these disqualifiers and the approved source, including any `design.md` mandate. Fix defects within scope. With a browser or screenshot tool, render the page, inspect it and fix visual defects. Otherwise continue and report it as unrendered. Say what you audited and how.

## Design source (route by what you were given)

1. **Figma connected (the spec says use it)** → pull the real design from Figma, build to the frames. Route: `ui/mcp.md`.
2. **Image provided** (pasted in chat, a path in the repo, or a URL) → replicate it pixel perfect. The image is both the look and the composition, so match it faithfully and do NOT embellish beyond it. Tokenize what you see (values into CSS, character into `design.md`) and derive the responsive and accessible behavior a single screenshot cannot show. Route: `ui/image.md`.
3. **A design system already exists** (`design.md`, tokens in the styling/theme system, or existing screens and components) → design the new page WITHIN that system, at the bar above: a full professional surface, consistent with what is already shipped. Route: `ui/existing.md`.
4. **No design yet: a described direction, a site, brand or `design.md` URL, or leave to choose one** → establish the design system first (the `frontend-design` skill when available, else derive it from the rules in `ui/generate.md` B2 and verify its contrast), record it in `design.md` (character + mandate + pointers) with the tokens written to CSS, then build to the bar above, maximalist and complete. Route: `ui/generate.md`.

**The source decides only which file Step 1 opens.** Every source, a ready `design.md` included, goes through all of: component or screen (Step 0.5) → detect the platform and its systems → Step 1 → the implementation phases and report.

## How the UI build fits the project's approach

The project's build approach (`flow/build.md` Step 2) decides when real data arrives, the phases below apply under every approach. Shell first on placeholder data is the Facade mode only, not the default. An end to end / tracer bullet slice binds to the real source (an API, browser storage) in the same pass; a Journey completes the whole user path for the phase.

---

## Step 0: Where the design comes from (one decision, made once)

Follow what the engineer said now, else what the governing spec recorded. Never ask again, and never default to Figma just because an MCP is connected. The spec records several (frames plus an existing theme) → the frames give look and composition, the existing theme keeps its token names and values.

**The recorded source can't be opened** (no MCP connected, a missing file, a dead or private URL, an image that was only in an earlier chat) → a missing prerequisite. Record the missing source and owner on the affected writable box per *Evidence note* in `SKILL.md`. Ask for access or an approved alternative. The tasks that need it stay open, the rest goes on. Never put a generated design in its place, and don't reopen what is settled.

Match it to the *Design source* list above. Screens or components named to match are the source themselves (`ui/existing.md`). Case 3 otherwise → **Step 0.1**. All else → **Step 0.5**.

No spec governs this UI, or the spec is silent on the design system → fall through to the detection in Steps 0.1 to 0.3. If detection settles nothing, ask *"How should I get the design for this?"* with options **From Figma (its MCP)** · **From a screenshot / images** · **From the existing `design.md` / current UI** · **No design, suggest a direction** (the picker adds Other), then proceed by their pick.

## Step 0.1: Check for existing design.md

Look in the affected workspace, then its ancestors up to the root. Ignore dependency and tool directories and other apps.

**Validate local and URL sources alike.** Accept `character`, `## Build mandate` and a pointer to the theme. Legacy inline `colors:` and `typography:` also work. Resolve relative pointers from the file or URL. The project theme wins for existing values. A required source or token file you cannot open → Step 0. A stub found during discovery → warn and continue detection. For an explicitly chosen stub, ask for the full source or an approved alternative.

Found and valid → the source is `ui/existing.md`. Skip Steps 0.2 and 0.3 only, continue with **Step 0.5**.
Not found → **Step 0.2 (brownfield check)**.

---

## Step 0.2: Brownfield check (no design.md, but is there existing UI?)

Before generating a fresh design system, check for an existing visual language to match; a new one over an existing app clashes with what's shipped. Search the affected app and its shared UI dependencies for:
- Styling, token, or theme files: wherever this platform keeps them (a CSS/token/theme file on web, the theme or style module on mobile or desktop).
- Component directories: the existing component or screen tree.

Found, and the task is one component or a change to an existing screen → match its neighbors with `ui/existing.md`, no question and no new `design.md`. Then **Step 0.5**.

Found, and it is a new page (brownfield): ask before proceeding, via your agent's interactive option picker (`AskUserQuestion` on Claude Code) or plain text options with the same choices:
- **question**: "There's no `design.md`, but this project already has UI. How should I get the design system?"
- **header**: "Design system"
- **options**:
  1. `Extract from existing code`: "Recommended, capture the design direction from the current tokens/components into `design.md`, pointing at the existing CSS tokens, so new UI matches what's shipped." → **Step 0.3**.
  2. `Use a reference`: "I'll give a screenshot, a `design.md` URL, or a site to work from." → route it as in Step 0.
  3. `Match a specific file`: "Build to mirror an existing component/page I name; I'll point you at it." → read that file's styles, treat them as the local source of truth, with `ui/existing.md`.

No existing UI (greenfield) → ask the Step 0 question, then **Step 0.5**.

### Step 0.3: Capture the design direction from existing code

The project's styling or theme system already holds the token values (the source of truth); do not copy them into `design.md`. Read the token/theme files and 3 to 5 representative components/screens to read the *system*, then write `design.md` as art direction (per `ui/generate.md` B2's schema): `source: extracted-from-code`, the character you observe, the composition and component patterns the app already uses, the build mandate, and a pointer to where the tokens live. Inconsistent codebase: note the dominant patterns and the variance. Show a short summary, confirm before building, then implement to the direction with that styling/theme system as the token source of truth.

---

## Step 0.5: Component or screen?

Determines prop API design, routing integration, file placement.

| Prompt contains | Build type |
|---|---|
| "screen", "page", "layout", "route", "dashboard", "view" | **Screen** |
| "component", "button", "card", "input", "modal", "badge", "dropdown", "toggle", "chip" | **Component** |
| Ambiguous | Ask |

If ambiguous, ask (as above):
```
"Is this a reusable component or a full page?"
  - Reusable component: isolated, takes props, no routing
  - Full page / screen: owns layout, integrates with router
```

**Component rules** (apply throughout all phases): define its props/inputs contract before any markup; export it from its own file the way this codebase does; no navigation imports and no screen level data fetching inside the component; if the project uses a component workbench (stories, previews), add its file alongside; file naming matches the convention of existing components.

**Screen rules** (apply throughout all phases): integrate with the platform's navigation system (its router or navigator); include at screen level the loading, error, and empty states it can really be in; wrap with the existing layout/shell component if the project has one.

---

## Detect the platform and what it is built with

Before building, read what the project already uses, from its manifest, config, and existing UI code, then build in that idiom. Never impose a specific tool or framework; use what is installed, the way it is meant to be used. Detect:

- **Platform and UI framework**: web, native mobile, cross platform mobile, or desktop, and the UI toolkit in use. It drives navigation integration, layout primitives, and image and font handling.
- **Styling and theming system**: how this project expresses styles and design tokens (a CSS framework, CSS modules with custom properties, or CSS in JS on web; the platform's stylesheet or theme system on mobile and desktop). Build styles its way, and put token values there, not in `design.md`.
- **Navigation system**: integrate a screen with the project's router or navigator.
- **Light and dark theme mechanism**: the project's way of switching themes (a class or media query on web; the platform appearance API elsewhere). Support both themes as a first class state, never an afterthought.
- **Icon set**: use whatever icon system is installed; never emoji or placeholder art. Size icons from a spacing token. Hide decorative icons from assistive tech; give a standalone interactive icon an accessible label.

Nothing installed yet for one of these: pick the platform's conventional, current best fit, note the choice in the report, and do not freeze a product name here.

---

## Step 1: Load the selected UI path

Read exactly one source file, the one the *Design source* list names for the case you settled.

After it has resolved tokens, assets, and design direction, read `ui/implementation.md` and follow it through the implementation phases (`checklist.md` in Phase 5) and report.
