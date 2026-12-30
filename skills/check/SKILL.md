---
name: check
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent
argument-hint: [verify | review]
description: "Confirm a change before merge. `/check verify` drives the real app to prove behavior against the spec (every criterion met, every surface built). `/check review` runs a senior code review on a fresh model, one that did not write the code. Verify after /develop, review before a PR. Findings go to docs/reviews/, code is never edited."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language. Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning; explain each in plain words. Never use an em dash or an en dash as punctuation; use short sentences, commas, or parentheses. Clear beats clever.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Both `/check` modes are optional. If you use both, verify first.

- **`verify`** (runtime proof): run the real app and watch the change behave. Proves it works and conforms to the spec (every acceptance criterion met, every specced surface built), which green tests never reveal. Read only on code. On a full PASS it ticks this feature's existing verify boxes, and sets `done` only when you say so. Typically after `/develop`.
- **`review`** (fresh model code review): a senior read of the diff on a **different model than wrote the code** (a model reviewing its own output shares its blind spots). Writes findings ranked by severity to `docs/reviews/`. Read only. Typically before a PR.

Neither mode edits code. Use `Edit` only for the workflow records the selected mode owns. The review subagent writes findings only and gets no `Edit`.

`verify` points failures at `/debug` or `/develop`; `review` reports findings to fix.

## Pick the mode (route before doing anything else)

First step, before reading any mode file or touching the repo. Look at what followed `/check`:

- **Starts with `verify` (or `run`)** → read `modes/verify.md`, then do *Project context* below with its *Protect values* scan, then follow the mode fully. Pass the rest (feature, scope, range) through.
- **Starts with `review`** → read `modes/review.md`, follow it fully. Pass the steering through unchanged (e.g. `/check review with opus`, `/check review uncommitted`).
- **Starts with `both`, or they answer `both`** → `verify` first, fully reported. Then offer `review` as a separate run and wait for a yes.
- **No mode word, or ambiguous** (bare `/check`, or a feature name with no mode like `/check auth`) → do NOT guess, do NOT default. Show the options below and **stop and wait** for the engineer's choice. Carry a feature name over as the target.

A mode they already named is settled: never ask for it again.

**How to present the choice (plain text, works on every agent, no interactive modal):**

Print exactly this, then stop and wait. Do not assume `verify` until they answer. Route on their typed word (`verify` / `review` / `both`).

```
Which check do you want to run? Type one:
  • verify  run the real app and prove the change works against its spec (usually right after /develop)
  • review  a fresh model senior read of the diff, ranked findings (usually right before a PR)
  • both    verify first, then ask before starting a separate review
```

No interactive picker or modal: a typed choice behaves the same in every AI tool.

## Project context

For `verify` only, before anything else in the project. `review` follows its own mode file. Load what the target needs, never every product, spec or requirements document.

<!-- PROJECT-CONTEXT:START (identical in /scope, /audit, /architect and /develop; edit all or none) -->
**Start at the repository root** (`git rev-parse --show-toplevel`). Without Git use the topmost project folder, asking if unclear. Run `git -C "<root>" ls-files --cached --others --exclude-standard`. Check ignored context files and `.workflow/` directly.
- Scope, `code in` and the request define the product. Only a named area narrows it. Include shared context. Give code helpers the absolute root, whole product or named area and expected workspaces. Check their map against manifests and scope. Scan gaps yourself before drawing conclusions. Exclude installed `.agents/skills/` and `.claude/skills/` from application discovery.
- **Records**: use existing scope and specs. Conflicting sets → show both and ask. Default to `docs/{scope,specs}/`, or `.workflow/` for published docs (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, Nextra).
- **Context**: open applicable files yourself from root through each touched area: `AGENTS.md`, `AGENTS.override.md` (replaces its sibling for Codex), `CLAUDE.md` and `.claude/CLAUDE.md`. Follow symlinks and real imports (`@path` outside code, never Markdown links) relative to their file once. Outside repo → name path and ask first. Without `AGENTS.md`, use Claude context. Only /audit offers migration.
- Material conflict → show both rules with paths and ask. Respect host precedence. Never merge conflicting rules or copy personal files (`CLAUDE.local.md`, home) into shared ones.
- **Secrets**: before reading context or imports, scan for credential assignments, token prefixes, URL credentials and private key headers. Return line numbers only. Read around hits. A method name like `GetToken()` alone is safe. Never expose values in output, files or briefs.
<!-- PROJECT-CONTEXT:END -->

## Portability (any OS, any agent)

Any Agent Skills client on macOS, Linux, or Windows. `git` is the only required CLI. Other shell snippets are POSIX reference, not literal scripts: use your agent's own cross platform file, process, and browser tools. Files always hold `/check verify <feature>`; in chat use your agent's form (`/check` in Claude Code, `$check` in Codex, else name the skill). Each mode file adds its own portability notes. No subagent support falls back to inline, noted per mode.

Bundled files: `modes/verify.md`, `modes/review.md`, plus `review-agent-prompt.md` and `review-guide.md` for review. Read only the mode file you routed to; resolve the review bundled files to absolute paths when spawning the reviewer.
