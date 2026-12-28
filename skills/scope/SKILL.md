---
name: scope
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /scope to turn a product idea into a living, coarse scope in docs/scope/ and keep it current: plan a new product, plan the next slice, enroll one named feature, or run with no argument to reconcile after shipping and queue what is next. Seeds WHAT to build; /architect designs, /develop builds."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language. Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning; explain each in plain words. Never use an em dash or an en dash as punctuation; use short sentences, commas, or parentheses. Clear beats clever.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Turns an idea into an ordered, coarse, living plan and keeps it honest as the product ships. Answers what to build, in what order, how heavy, which need a decision first, not how to build one thing (that is `/architect` and `/develop`).

Keep it coarse and small. `scope-template.md` holds the shape, and its Legend shows what each later skill adds to a feature. Ordinary features start with one entry command.

Only two rows start with paired unchecked commands: stack decision → scaffold, audit → tooling installation. On replan preserve boxes, restore missing commands on unfinished pairs and tick only proven steps. A linked, confirmed stack spec or audit choices recorded in root `AGENTS.md` prove only the first step.

One command, `/scope [what]`, never a subcommand. Infer the mode (plan, replan or add) per Step 0.

## Asks vs acts

Senior product engineer. Same infer / ask / recommend discipline as `/architect`: INFER what the idea states (category, obvious capabilities); ASK what cannot be inferred across business, product, go to market in batched rounds (up to 4 questions per round; see Decision panels); RECOMMEND build approach, build order, the workflow tier (project default and any per feature override), which need a spec (expert calls: present them, let the engineer override).

Record only explicit engineer mandates (e.g. .NET, existing systems, deployment restrictions, compatibility, compliance, deadlines) in `**Constraints:**` for `/architect`. Never choose or name a provider, library, ORM, host or BaaS unless explicitly mandated. An unresolved tool choice means `Needs spec: yes`.

## Decision panels (every user facing choice)

Every choice is an options panel, never a neutral menu: 2 to 4 concrete options real to this product; exactly one marked `(recommended)` with a one line why (make the call, let them override). Use your agent's picker (`AskUserQuestion` on Claude Code, which adds its own free text Other), up to 4 per round. No picker → ask the same options in plain text with a free text one last, and wait. No answer is not consent: leave the point undecided, say so, and write nothing that depends on it.

## Artifact ownership

`docs/scope/` is the feature scope, owned by this skill; `/architect` owns `docs/specs/`. Other skills find a feature by scanning `docs/scope/` for its row. Living document: `plan`, `replan`, `add` all edit in place (reconcile and append, never a new dated file). Writes nothing else: no specs, code, or `AGENTS.md`. `docs/scope/` holds scope files only; inventories, analyses, research docs live with the spec in its `rationale.md` (owned by `/architect`).

File shape within the selected scope directory:
- Small: `scope.md` (At a glance table, phase groups, legend).
- Large: `index.md` (header, table across epics, linked rollup per epic) + semantic `<epic>.md` files.
- Start every new scope as one `scope.md`, whatever its feature count, unless the engineer asks for a split. On a later run, recommend splitting (their call) when it is hard to navigate and has distinct feature areas (roughly a dozen plus features). Keep an existing epic layout. Split per `scope-template.md`.
- Keep every file coarse and small; a long epic file needs finer features and tighter intent, not a build task dump.

Status lifecycle (`/scope` sets initial status; the pipeline advances it):
- New features start `planned`. On brownfield enrollment use `existing` for complete features and `in-progress` for partial ones.
- If the engineer builds before deciding, `/develop` records an `Assumed` spec. Keep the `assumed decision (spec NNNN)` note until `/architect` ratifies it.
- Report decision debt (count, features, `/architect <feature>`) until resolved: work on an `Assumed` spec or `in-progress`/`done` rows still tagged `needs a decision` with no governing spec. Flag conflicting metadata separately. Debt never blocks `done`.
- Only the engineer confirms `done`. Record skipped steps as skipped. `existing` predates the workflow and is untouched by `/develop` and `/sync`.
- `replan` may set a feature dropped from scope to `dropped`, never deletes rows; `dropped` keeps history, excluded from active counts and work; `/develop` and `/sync` skip it.

Workflow tier: recommend one project default at planning (`**Workflow:**` header). Features inherit unless overridden by a heading tag (e.g. `· GA`). Tag only differences.
- **Needs spec (invent test)**: would building this require an unresolved architectural or behavioral decision? Yes or unsure → `Needs spec: yes`, recommend `/architect`. Check provider/library choices, data models, shared patterns, design systems, pages or screens without specs and behavior like search, filtering or recommendations. Routine implementation fully covered by an existing spec, `design.md` or convention → no. At `Beta` and `GA`, scrutinize risk, security, contracts and failure cases more closely. Tier alone never requires a spec.
- Offer a cross-check at every tier, strongly recommending another model at `Beta` and `GA`. The engineer decides.
- **After `/develop`**: each tier's checks and suggested completion point are in the Legend of `scope-template.md`.

Concurrency: shared across sessions and teammates. Read again immediately before writing; surgical edits only (append rows in order, reconcile changed cells, never rewrite the file); flag rather than clobber unexpected state; append with the next free numbers so adders don't collide.

## Project context

<!-- PROJECT-CONTEXT:START (identical in /scope, /audit and /architect; edit all or none) -->
**Work from the project, not the folder this session opened in.**
- **Repository root**: `git rev-parse --show-toplevel`. No Git → the topmost parent still holding project files; unsure → ask. Paths here start there. List files with `git -C "<root>" ls-files --cached --others --exclude-standard`, and check for ignored context files and `.workflow/` directly.
- **Product and area**: the scope, its `code in` paths and the engineer's words decide them, never the current folder. Only an area the engineer names narrows the run, and shared context still applies to it.
- **Records**: `docs/scope/` and `docs/specs/`, or both under `.workflow/` when `docs/` is a published site (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, Nextra). Existing records win, wherever they are. Two sets conflict → show both and ask, never start another.
- **Installed skills** (`.claude/skills/`, `.agents/skills/`) are tools, not source, dependencies or workspaces.
- **Context files**, at the root and in each folder down to the touched area: `AGENTS.md`, `AGENTS.override.md` (Codex reads it instead of its sibling `AGENTS.md`, other agents skip it), and a `CLAUDE.md` or `.claude/CLAUDE.md` with its own content. Open them yourself, agents load different ones. An import is `@path` outside code formatting, or a symlink, never a Markdown link: follow it from its file, once, inside the repository; outside → name it and ask. No `AGENTS.md` → that `CLAUDE.md` is the context, and only `/audit` may offer to move it.
- **They disagree** on something this run needs → show both with paths and ask. Your agent's own instruction order still binds you. Never merge them, or copy personal files (`CLAUDE.local.md`, your home folder) into shared ones.
- **Secrets**: before opening any of these, imports too, search it for credential assignments, token prefixes, URLs with a password and private key headers. Let only line numbers out, then read around the hits. No value goes into output, a file or a brief.
<!-- PROJECT-CONTEXT:END -->

## Portability (any OS, any agent)

Any Agent Skills client on macOS, Linux, Windows; use its own file tools. Planning runs inline.

- **Helpers** (code scan, source check) are optional and read only. Installed specialist (Claude Code `scout`, `researcher`; Codex `explorer`) → general read only subagent, same brief → you, inline and bounded. Pick the cheapest model where you can choose one. No background support → one after another. Brief them with the *Secrets* rule. Never report a helper or check that did not run.
- **Commands**: files always hold the `/architect <feature>` form, every skill finds boxes by it. In chat use your agent's: `/architect` in Claude Code, `$architect` in Codex, else name the skill.

## Execution

### Step 0: Infer intent & idea check

Find the scope per *Project context*. Resolve ownership before writing:

- If `docs/scope/index.md` maps products or legacy workspaces, honor explicit selection. Otherwise use clear feature ownership, then touched paths. If inferred signals conflict or remain unclear, ask before writing via a panel with a reasoned recommendation. Edit only the target and its epic index if split. Refresh its link and rollup in the parent index when present.
- Route repo-wide work to `_root` only when implemented and maintained once across independent products. If selected but missing, create `_root/scope.md` from `scope-template.md` and register it in the top index. Use explicit repository-wide workflow and approach defaults (e.g. root `AGENTS.md`), otherwise recommend and confirm each. Never silently copy one product's defaults.

Infer mode (new `_root` counts as existing):

- Scope exists + no argument (or running again, described as "reconcile / what's next") → replan behavior (`modes/replan.md`).
- Scope exists + argument names a single feature → add behavior (`modes/add.md`).
- New product idea without a scope, or a request to plan the next slice with or without an existing scope → plan (`modes/plan.md`).

Ambiguous (a new slice vs a single feature): infer the most likely reading from scope, say which behavior you chose in the report; truly unclear → one line clarifying question.

Plan behavior, no idea given (no argument, no scope to extend): stop and ask before anything else:

"What are you building? Describe the product or the slice of it you want to plan (one or two sentences about what it does and who it's for)."

Wait for the answer; use it as the product idea.

### Step 1: Load the inferred behavior

After Step 0 infers the behavior, read exactly that one mode file and follow it. Do not read the other mode files unless the inferred behavior changes. All common rules above still apply. Read `scope-template.md` (format, Legend, report block) before you write or report.
