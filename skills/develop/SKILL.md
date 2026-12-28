---
name: develop
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /develop to build a feature, UI or backend, from an approved design, scaffold the project from its stack decision, or install the tooling /audit recorded. If something load bearing is undecided and no spec records it, it stops and routes you to /architect; otherwise it reads the spec plus AGENTS.md, builds, and advances the scope."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language. Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning; explain each in plain words. Never use an em dash or an en dash as punctuation; use short sentences, commas, or parentheses. Clear beats clever.
<!-- OUTPUT-STYLE:END -->

## What this skill does

The builder: turns a spec plus project conventions into working code. Tracks: **UI** (components, pages, layouts), **Logical** (APIs, workers, jobs, command line tools, libraries, data layers, integrations), or both. Two operations have their own flow: **scaffold** and **tooling**. Step 0 gates on the spec so load bearing choices (an auth approach, a payment provider) are decided in `/architect`, not silently invented partway through the build.

Gates, then acts: no upfront question rounds like `/architect`. Infer from the spec, `AGENTS.md` and codebase, recommend local implementation choices, and ask only what the design left open.

## Artifact ownership (the one rule, every guide follows it)

| File | You may write | Never |
|---|---|---|
| App code | What the request covers, with its project config, CSS/tokens, `design.md`, and tests in a runner the project already has | Unrelated code or workspaces |
| Scope | This feature only: status (table and heading together), milestone and `Build it` boxes, the scaffold, tooling or `Apply it` box you ran, code pointers, evidence notes, a step the engineer says to skip | New files in `docs/scope/`, other features, planning choices, `Verify it`, `Test it` and other skills' boxes |
| A spec's status line (umbrella: only the `index.md`'s) | Build starts: `Proposed` → `In Progress`. Feature `done`: `In Progress` → `Accepted` | Any move out of `Assumed`, or from a state you did not expect: flag it |
| A spec's `## Build plan` | Tick your tasks. No scope row → the evidence note ends the task line | Add, reword, reorder or remove tasks |
| Everything else in a spec | Only `flow/records.md`: a new `Assumed` stub, an assumption the engineer authorized added to one, `verify.md` | Decisions, requirements, criteria, contracts, rationale, `## Follow-up` |
| `AGENTS.md`, `CLAUDE.md` | A link target, only when approved in a spec promotion (`flow/records.md`) | Anything else: `/audit` and `/sync` own them. Report what they should record |

- **Before each write to a shared file** read it again and change only the intended lines. Someone else changed that record → do not overwrite it, show what moved and ask.
- **Missing work.** Splitting an approved task into steps is yours, inside that task. Work that changes approved behavior, a criterion, a contract or the design goes to `/architect <feature>: <what is missing>`, never quietly into the plan.
- **Evidence note**, at the end of each box you worked on, ticked or not: date, workspace, what ran and against what, the result. Box still open → also what already exists, what is unproven, and who does what next, e.g. `(2026-01-15: api, dotnet build src/Api passes; migration AddOrders generated and reviewed, not applied, the DBA deploys it, live schema unchecked)`. Replace the old note, no logs or secrets. The next session, in any agent, resumes from these notes.
- **`done` is the engineer's call.** Offer it, never gate on it, set it only on their yes. Record skipped stages as skipped. A blocked or unproven criterion stays reported as unproven even then. An `Assumed` spec does not block `done`, it stays flagged as owing ratification.

## Project context

**Scan first, read second.** This comes before every other read, on every route: feature, resume, tooling, scaffold, git. It is also the first thing in every helper's brief, pattern included.

1. **List paths only**: `git ls-files`, a filename search, `git status --short`. Show no contents yet.
2. **Scan each file you are about to open**: `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md` and what they import, at root and nested, then scope, specs, notes and logs. Only line numbers may come out:
```sh
P='(passw(or)?d|pwd|secret|(api|access|account)[ _-]?key([ _-]?id)?)[a-z0-9_]*([^a-z0-9(]*[:=]|[^a-z0-9(]+(is +)?[^ ]*[0-9])|token(_[a-z0-9_]+)?[^a-z0-9(]*[:=]|(api|access|auth) ?token +(is +)?[^ ]*[0-9]|authorization[^a-z0-9]*[:=]|(bearer|basic) +([^ ]*[0-9_=]|[^ ]{16})|://[^ ]*@|eyJ[a-z0-9_-]{10}|private key'
grep -niE "$P" "$FILE" | cut -d: -f1            # PowerShell: (Select-String $P $FILE).LineNumber
sed -nE "${N}s#($P).*#[hidden]#Ip" "$FILE"      # hit line N, up to where the value starts
```
3. **Read around the hits.** Every other line reads normally: `GetToken()`, `Sms:ApiKey`, "design tokens" are facts, not secrets. Of a hit, read only the part before the value, or find the fact in the code. What stays hidden is *not established*, never "does not exist".

- No `grep` or `sed` → any search that returns only positions or a count, never the line.
- A diff, a log and command output are contents too: `git diff | grep -niE "$P" | cut -d: -f1` before you show one. Pass no secret as an argument.
- **Files that hold values** (`.env*`, `appsettings*.json`, `local.settings.json`, `NuGet.config`, `.npmrc`, compose, CI and MCP config) stay out of bulk reads and searches. Take key names only (cut at the `=` or `:`), then the one harmless value you need. Never open a private key.
- No value goes into chat, a brief, a commit, a spec, a note or any file. What your agent loaded before this skill started is outside your control: don't repeat it.

<!-- PROJECT-CONTEXT:START (identical in /scope, /audit, /architect and /develop; edit all or none) -->
**Start at the repository root** (`git rev-parse --show-toplevel`). Without Git use the topmost project folder, asking if unclear. Run `git -C "<root>" ls-files --cached --others --exclude-standard`. Check ignored context files and `.workflow/` directly.
- Scope, `code in` and the request define the product. Only a named area narrows it. Include shared context. Give code helpers the absolute root, whole product or named area and expected workspaces. Check their map against manifests and scope. Scan gaps yourself before drawing conclusions. Exclude installed `.agents/skills/` and `.claude/skills/` from application discovery.
- **Records**: use existing scope and specs. Conflicting sets → show both and ask. Default to `docs/{scope,specs}/`, or `.workflow/` for published docs (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, Nextra).
- **Context**: open applicable files yourself from root through each touched area: `AGENTS.md`, `AGENTS.override.md` (replaces its sibling for Codex), `CLAUDE.md` and `.claude/CLAUDE.md`. Follow symlinks and real imports (`@path` outside code, never Markdown links) relative to their file once. Outside repo → name path and ask first. Without `AGENTS.md`, use Claude context. Only /audit offers migration.
- Material conflict → show both rules with paths and ask. Respect host precedence. Never merge conflicting rules or copy personal files (`CLAUDE.local.md`, home) into shared ones.
- **Secrets**: before reading context or imports, scan for credential assignments, token prefixes, URL credentials and private key headers. Return line numbers only. Read around hits. A method name like `GetToken()` alone is safe. Never expose values in output, files or briefs.
<!-- PROJECT-CONTEXT:END -->

## Portability (any OS, any agent)

Any Agent Skills client on macOS, Linux, Windows; use its own file tools. Bundled files are relative to this skill's folder. A missing CLI, SDK or package source is reported, never installed globally.

- **You write all code on the main thread.** Helpers only read: the installed specialist (code: Claude Code `scout`, Codex `explorer`; web: `researcher`) → a general read only subagent, same brief → you, inline and bounded. Cheapest model where you can choose one. No background support → one after another. No web helper but web access → look it up yourself. No web → build from knowledge, say so. Brief: absolute root, product, workspaces, exact task, the *Scan first* rules. Check the returned map against the workspaces you know and fill gaps before relying on it. Never report a helper, check or independent review that did not run.
- **Extensions**: `## Agent skills` lists what was chosen, not what your session has. Check the skill is on disk where your agent reads, or the server's tools are visible. Missing → use the convention the files state, say so, install nothing.
- **Questions**: your picker (`AskUserQuestion` on Claude Code), else the same options as plain text with a free text one last, then wait. No answer is not consent: do nothing that depends on it.
- **Commands**: files always hold `/develop <feature>`, every skill finds boxes by that text. In chat use your agent's form: `/develop` in Claude Code, `$develop` in Codex, else name the skill. Same for every command you suggest.

## Execution

### What was asked, and where

Resolve root, product and workspaces per *Project context*, then route. First match wins:

| Request | Do |
|---|---|
| Install recorded tooling: `/develop tooling`, with or without a workspace, or the `Install the tooling` box | Checks below, then `flow/tooling.md` instead of Steps 0 to 4 |
| Create the project or a missing workspace: `/develop stack & architecture`, `scaffold`, or the `Scaffold from the decision` box | Checks below, then `flow/scaffold.md` instead of Steps 0 to 4 |
| A feature, task, page, service or change (a product feature that happens to be about tools is one) | Checks below, then Step 0 |
| Nothing named | The first `in-progress` feature, else the first `planned` one, whose next unticked box is a `/develop` command. Name it before you build. Everything left in it is blocked → say so and offer the next one. Two products or no clear pick → ask |

A feature needs a project to build into. A workspace it needs has no manifest and no source → stop: "No project found to build into. Run the scaffold step first (`/develop stack & architecture`, per your architecture spec), then run `/develop` again."

**Freshness and collaboration**, before any change (skip silently if solo, offline or without git). `git fetch` quietly. Base = the remote's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`), else what `AGENTS.md` names, else the only one of `main` / `master`; unclear → ask. Warn and let them choose when:
- `git rev-list --count HEAD..<remote base>` is above 0: "You're N commits behind `<base>`. A teammate may have already changed or shipped this. Pull first, then run again."
- `git status --short` shows work in the area you'll touch: "You have uncommitted changes here. Commit or stash first so this build doesn't tangle with them." Work of this same feature left by an earlier session is yours to continue (`flow/build.md` Step 3).
- The feature is `in-progress` and its code area has recent commits by another author (`git log --format='%an' -- <area>`): coordinate before continuing.

**Git.** The nearest `AGENTS.md` `## Git` says `integration: on`, or the engineer asks for a git action → read `flow/git.md` first. Absent or `off` → no init, branch, switch, stage, commit or push. Always: never discard, stash, reset or overwrite work you did not make.

**Database writes** need approval on every track and operation: a migration, a seed, an app start that migrates or seeds, a request through the running app. Before the first one read `logical-guide.md` Phase 2. No answer → no write.

**Live effects** need the same care on every track and operation: email, SMS, a payment, a published event, messages taken from a shared queue, stored files uploaded or deleted, a job on a shared environment, any call that starts a real process elsewhere.
- Before an app start, job run, request or test that could cause one, read what it triggers and which target the configuration really reaches. Builds, pure code and isolated tests need no question.
- Prefer the sandbox, emulator or test substitute the project or the engineer approved.
- Shared or live target, or you can't tell → ask, naming operation and target. A key, an SDK or an open connection is not permission. Hold only that operation, go on with the rest. A yes covers that operation on that target for this session: don't ask twice, don't stretch it.
- Report how far each integration got: built · checked against a substitute · against the provider's sandbox · against the approved live target · not verified.

### Step 0: The spec gate (always first)

Is a decision owed and unrecorded? Do NOT judge this by introspection ("do I feel like I'm inventing something?"), the build model rationalizes a real decision as "just wiring" and waves it through. Use a positive **input coverage** test:

> **Enumerate every value this build must take in, produce, compute, or display (from the acceptance criteria and the spec's design). For each, does the spec name where it comes from (an input, a DB column, a derivation from a named value, a prior decision)? Any required value with no named source is an owed decision.**

A decision is also owed when you'd have to invent:

- **A provider, library, integration, data model, or cross cutting pattern** (e.g. auth provider, DB/ORM, caching strategy).
- **What a new UI page or screen shows and does** (sections, content, actions, states). Owed unless the spec, the request, or the frames or image it names pin it down; a picture settles look and layout, never the behavior behind it. **Where the look comes from** is a separate question and never needs `design.md` to exist: a design file, an image, existing screens, a reference site, a described direction, or leave to generate one all count, and `ui-guide.md` asks when none is recorded. A recorded source you can't open is a missing prerequisite, not an open decision.
- **A feature's behavior** (search, a wizard: "what exactly should it do?" is open). Owed unless a spec defines it.

**"Local implementation detail" means ONLY** a choice among options the spec's named sources already permit: a loop style, a variable name, which helper to call. The moment a choice **determines a value's source, or a behavior an acceptance criterion constrains**, it is load bearing, however small it looks. Deriving "the user's today from the timezone on their last read row" picks the source of a value an AC constrains, so it is owed (an illustration, not a rule about timezones). NOT owed for genuine pure implementation: a small bug fix, a component in the existing design, wiring pieces whose sources the spec already names, a copy tweak, anything an existing spec/`design.md`/`AGENTS.md` fully governs. Unsure → treat as owed and ask.

An `Open decision` the spec already records does not stop the whole feature: it blocks the tasks that need it, and Step 3 finds the rest.

**Check, in order** (never load the whole docs tree or unrelated rows, workspaces or specs):
1. **Locate the feature** in the product's At a glance table (`scope.md` or `index.md`), then its section, possibly in a linked epic. One feature can span workspaces. Read defaults from this header. Ambiguous or malformed → ask. `needs a decision` without a spec pointer signals an outstanding decision.
2. **Open the governing spec via the feature's `spec` pointer**, build sections only (`flow/build.md` Step 2). No pointer → a targeted look in the specs dir mirroring the scope file's (`docs/scope/<x>/` → `docs/specs/<x>/`). Then its state (`Not adopted` and `Superseded` win over every other row):

| Spec | Do |
|---|---|
| Linked `Proposed` or `In Progress` | Agreed. Build, or resume |
| `Assumed` | Build against the recorded assumption. It stays `Assumed` throughout |
| `Accepted`, buildable | Already shipped. New work on it → confirm first |
| Decision only (no `## Build plan`), linked or `Accepted` | Governs. Derive the steps from the decision and the box's `Done when`. Never ask it for requirements or criteria |
| `Superseded by` | Follow the link, the replacement governs |
| `Proposed`, not linked | A draft, or accepted without a scope row. Show its open points and ask whether it is agreed. No answer → do not build from it |
| `Not adopted`, a child its umbrella does not list, another product's spec | Governs nothing |

3. The **nearest** `AGENTS.md` may already record the decision ("the auth provider is already chosen") → proceed without a new spec.

Decision owed and unrecorded → don't guess, don't silently stop. Ask:

- **question**: "This looks like it needs an architecture decision first: `<name the specific load-bearing choice, e.g. 'which auth provider + session model'>`. How do you want to handle it?"
- **header**: "spec first?"
- **options**:
  1. `Architect it first`: "Recommended. Capture the decision in a spec before building, so the build has a spec." → end here with the handoff below. Do not build.
  2. `No, not needed`: "I've judged there's no real decision here; build directly." → build.
  3. `Build now, record it as an assumed spec`: "Build it, but write the assumption down first so the decision lives in the repo, not just this chat. It stays flagged as owing ratification (`/architect`), but never blocks marking the feature `done`." → read `flow/records.md`, write the `Assumed` spec, then build.

Handoff on `Architect it first`: `/architect <feature>: <the specific decision to settle>`, then `/develop <task>` again once the spec exists.

### Steps 1 to 4: the build flow

Gate cleared → read `flow/build.md` and follow it. Not before, and not when the gate ends the run.

## Reference files (read each only when its trigger applies)

- Feature build: `flow/build.md`, then `ui-guide.md` (UI) and/or `logical-guide.md` (Logical)
- During a feature build: a .NET project's code or project files change → `logical/dotnet.md` · a job, worker, message, import, export, command line tool or audit trail → `logical/interfaces.md`
- Project or workspace creation: `flow/scaffold.md` · Recorded tooling: `flow/tooling.md`
- Git integration on, or a git action asked for: `flow/git.md`
- Recording an assumption, or saving verify steps: `flow/records.md`
- Accessibility checklist (UI track, Phase 5): `checklist.md` · Project design system: `./design.md`
