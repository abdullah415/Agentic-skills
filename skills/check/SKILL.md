---
name: check
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent
argument-hint: [verify | review]
description: "Confirm a change before merge. `/check verify` drives the real app to prove behavior against the spec (every criterion met, every surface built). `/check review` is a senior code review of a feature, PR or local change, by a different model than wrote it where your agent can. Verify after /develop, review before a PR. Code is never edited."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language. Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning; explain each in plain words. Never use an em dash or an en dash as punctuation; use short sentences, commas, or parentheses. Clear beats clever.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Both `/check` modes are optional. If you use both, verify first.

- **`verify`** (runtime proof): run the real app and watch the change behave. Proves it works and conforms to the spec (every acceptance criterion met, every specced surface built), which green tests never reveal. Read only on code. On a full PASS it ticks this feature's existing verify boxes, and sets `done` only when you say so. Typically after `/develop`.
- **`review`** (senior code review): a static read of the exact change, by a **different model than wrote it** where your agent can (a model reviewing its own output shares its blind spots). It says how independent and complete the review really was. Writes findings ranked by severity to `docs/reviews/`, and ticks this feature's existing review box when the review counts. Typically before a PR.

Neither mode edits code. Use `Edit` only for the workflow records the selected mode owns. A review helper writes at most its report and never uses `Edit`.

`verify` points failures at `/debug` or `/develop`; `review` reports findings to fix.

## Pick the mode (route before doing anything else)

First step, before reading any mode file or touching the repo. Look at what followed `/check`:

- **Starts with `verify` (or `run`)** → read `modes/verify.md`, then do *Project context* and *Rules both modes share* below, then follow the mode fully. Pass the rest (feature, scope, range) through.
- **Starts with `review`** → read `modes/review.md`, then the same two sections, then follow the mode fully. Pass the steering through unchanged (e.g. `/check review with opus`, `/check review uncommitted`).
- **Starts with `both`, or they answer `both`** → `verify` first, fully reported. Then offer `review` of the same target as a separate run and wait for a yes.
- **No mode word, or ambiguous** (bare `/check`, or a feature name with no mode like `/check auth`) → do NOT guess, do NOT default. Show the options below and **stop and wait** for the engineer's choice. Carry a feature name over as the target.

A mode they already named is settled: never ask for it again.

**How to present the choice (plain text, works on every agent, no interactive modal):**

Print exactly this, then stop and wait. Do not assume `verify` until they answer. Route on their typed word (`verify` / `review` / `both`).

```
Which check do you want to run? Type one:
  • verify  run the real app and prove the change works against its spec (usually right after /develop)
  • review  a senior read of the diff with fresh eyes, ranked findings (usually right before a PR)
  • both    verify first, then ask before starting a separate review
```

No interactive picker or modal: a typed choice behaves the same in every AI tool.

## Project context

Both modes, before you open project files. Load what the target needs, never every product, spec or requirements document.

For Git path lists (`ls-files`, `status --short`, `diff --name-status`) add `-z`. Parse NUL fields from raw bytes, including both paths of a rename or copy (destination first in `status -z`, source first in `diff`). Keep names literal, including Arabic, spaces and brackets. Use `git --literal-pathspecs` when selecting exact paths. If names cannot round trip, report the gap.

<!-- PROJECT-CONTEXT:START (identical in /scope, /audit, /architect and /develop; edit all or none) -->
**Start at the repository root** (`git rev-parse --show-toplevel`). Without Git use the topmost project folder, asking if unclear. Run `git -C "<root>" ls-files --cached --others --exclude-standard`. Check ignored context files and `.workflow/` directly.
- Scope, `code in` and the request define the product. Only a named area narrows it. Include shared context. Give code helpers the absolute root, whole product or named area and expected workspaces. Check their map against manifests and scope. Scan gaps yourself before drawing conclusions. Exclude installed `.agents/skills/` and `.claude/skills/` from application discovery.
- **Records**: use existing scope and specs. Conflicting sets → show both and ask. Default to `docs/{scope,specs}/`, or `.workflow/` for published docs (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, Nextra).
- **Context**: open applicable files yourself from root through each touched area: `AGENTS.md`, `AGENTS.override.md` (replaces its sibling for Codex), `CLAUDE.md` and `.claude/CLAUDE.md`. Follow symlinks and real imports (`@path` outside code, never Markdown links) relative to their file once. Outside repo → name path and ask first. Without `AGENTS.md`, use Claude context. Only /audit offers migration.
- Material conflict → show both rules with paths and ask. Respect host precedence. Never merge conflicting rules or copy personal files (`CLAUDE.local.md`, home) into shared ones.
- **Secrets**: before reading context or imports, scan for credential assignments, token prefixes, URL credentials and private key headers. Return line numbers only. Read around hits. A method name like `GetToken()` alone is safe. Never expose values in output, files or briefs.
<!-- PROJECT-CONTEXT:END -->

## Rules both modes share

**Protect values.** Before reading a file, log, diff or output that may hold secrets, you and any helper must use the full pattern below unchanged. Adapt only the command to your shell. Return only matching line numbers. If you can't run the full scan safely, leave the contents unread and block only checks that need them.
```sh
P='(passw(or)?d|pwd|secret|(api|access|account)[ _-]?key([ _-]?id)?)[a-z0-9_]*([^a-z0-9(]*[:=]|[^a-z0-9(]+(is +)?[^ ]*[0-9])|token(_[a-z0-9_]+)?[^a-z0-9(]*[:=]|(api|access|auth) ?token +(is +)?[^ ]*[0-9]|authorization[^a-z0-9]*[:=]|(bearer|basic) +([^ ]*[0-9_=]|[^ ]{16})|://[^ ]*@|eyJ[a-z0-9_-]{10}|private key'
# Bash: grep exits 1 for no matches, 2 for errors
(set -o pipefail; grep -niE "$P" -- "$FILE" | cut -d: -f1)
# PowerShell: (Select-String -Pattern $P -LiteralPath $FILE -ErrorAction Stop).LineNumber
```
- In PowerShell, split in-memory text once (`$lines = $text -split '\r\n|\n|\r'`). Pipe those lines, including blanks, through `Select-String -Pattern $P -ErrorAction Stop`. Use only `LineNumber` (one based) to mask those same lines. Never scan a multiline string as one item.
- Check the producer separately before releasing any excerpts. For native Git in PowerShell capture `$LASTEXITCODE` immediately, or wait for each process and check its `ExitCode`. `$?` alone is insufficient. A failed read or scan → withhold that input.
- `.env*`, `appsettings*.json` and other config that holds values: key names only.

**Which spec governs.** Follow the feature's row (the product's At a glance table, possibly a linked epic) to its spec pointer. No pointer → match the feature in the specs folder mirroring that scope. Ambiguous → ask.
- `In Progress`, `Accepted`, `Assumed`, or `Proposed` with a link from the row → governs. `Assumed` stays `Assumed`: say so in the report.
- `Superseded by` → follow the link, unless the engineer asked about the old version.
- `Proposed` without a link → a draft, it replaces nothing. Nothing else governs → ask whether it is agreed.
- `Not adopted`, a child its umbrella does not list, another product's spec → governs nothing.
- Umbrella → its `index.md`, then only the children in the target. Children number separately: always write `0003 AC-1`.

## Portability (any OS, any agent)

Any Agent Skills client on macOS, Linux, or Windows. `git` is the only required CLI. Other shell snippets are POSIX reference, not literal scripts: use your agent's own cross platform file, process, and browser tools. Files always hold `/check verify <feature>`; in chat use your agent's form (`/check` in Claude Code, `$check` in Codex, else name the skill). Each mode file adds its own portability notes. No subagent support falls back to inline, noted per mode.

Bundled files: `modes/verify.md`, `modes/review.md`, plus `review-agent-prompt.md` and `review-guide.md` for review. Read only the mode file you routed to. A helper gets bundled files as absolute paths.
