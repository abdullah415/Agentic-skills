---
name: architect
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /architect when choosing between approaches, designing a feature or page, picking a tech stack, or when /develop says a decision is owed, anytime a load bearing technical decision is unmade. Asks deep questions, recommends an answer, and writes a build spec to docs/specs/. Owns all spec files."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language. Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning; explain each in plain words. Never use an em dash or an en dash as punctuation; use short sentences, commas, or parentheses. Clear beats clever.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Runs structured discovery, weighs options, and writes or updates a build spec in `docs/specs/`. Any stack, any mix of workspaces. Four modes:

| Mode | When | Design behaviour | Spec kind |
|---|---|---|---|
| `FEATURE` | A new feature, page, job or integration, with or without existing code | First principles design, reading only what it must fit | Buildable |
| `ARCHITECTURE` | Choosing a stack, a foundational structure, or one shared layer of it | Stack evaluation from the project's own forces, reading any system that already exists | Decision only |
| `ENHANCEMENT` | Improving, replacing, migrating or scaling something that exists | Read existing code + specs, focused option comparison | Buildable |
| `CROSS-CUTTING` | Standardising one concern (error handling, logging, auth, naming) across a stated part of the codebase | Sample current state, define the standard precisely, recommend enforcement | Decision only |

A **buildable** spec has `## Requirements` and a `## Build plan`. A **decision only** spec has neither: it IS the decision, and the feature that carries it out derives its steps at `/develop` time.

**Operations.** Nothing that governs today changes until the engineer accepts:

- **Create**: new decision → new spec.
- **Update**: evolving an existing decision → edit that spec in place.
- **Supersede**: replacing a past decision → new spec, then the old one's status line.
- **Ratify**: deliberating an `Assumed` spec, one `/develop` recorded because the engineer chose to build before deciding. Only `/architect` clears `Assumed`, and it never creates one.

**Status** is the `**Status**:` line of the single file or `index.md`. **Creating a spec sets it; editing one keeps it.** This table is the only rule for it. "Linked" means a scope row's `spec` cell points to it, or is about to:

| Operation | Until Accept | After Accept |
|---|---|---|
| Create, linked | `Proposed` | Stays `Proposed`: accepting ratifies content. `/develop` moves it to `In Progress`, then `Accepted` once the engineer calls the feature `done` |
| Create, decision only, no row | `Proposed` | `Accepted`, the decision is in force |
| Create, buildable, no row | `Proposed` | Stays `Proposed`, because `Accepted` means shipped |
| Create, only documents what already shipped | `Accepted` | `Accepted` |
| Update | File untouched | **The status it had**, whatever that is, new tasks or not. One exception: the engineer chose to reopen a shipped (`Accepted`) feature for new work → `In Progress` |
| Supersede | New file `Proposed`, old one untouched | New: as for Create. Old: `Superseded by` the new one |
| Ratify, the assumption held | Still `Assumed`, file untouched | Its row's state: `done` → `Accepted`, otherwise `In Progress` |

An umbrella child carries no status line, ever. Adding or updating a child is an update of its umbrella. New work on an `existing` feature is not documentation: its new spec starts `Proposed` like any other.

Writes no application code, scaffolds nothing, installs no project dependency, runs no migration, and never updates `AGENTS.md`/`CLAUDE.md` (/audit and /sync own those).

## Subagents (main thread writes; subagents only read, fetch, or cross check)

The main thread runs the conversation and writes the spec; it never hands the writing or any fix to a subagent. Every subagent is read only, has its model set explicitly, and gets a brief that opens with the *Secrets* rules from pre-flight, written out: no helper, named or general, knows them otherwise:

- **Read the codebase** (cheapest model, the code helper): when there is a lot of existing code to read. Returns a compact map, never file dumps.
- **Fetch from the web** (cheapest model, the web helper): the current landscape check and Agent Skill / MCP discovery, each only after the engineer agreed to it. Returns a compact summary, never raw pages. The links go into the spec's References for a human; no later step fetches them again.
- **Cross check the drafted spec** (a capable model): returns a critique, writes nothing. **Always ask** whether to run it; see `internal/after-subagent.md`.

Helper names and fallbacks per agent: *Portability*. A type that is not installed → a general read only subagent with the same brief. No way to choose its model → use what you get. No background support → run it blocking. Never report a pass that did not run.

## Asks vs acts

Sort every open point before asking anything:

| What it is | What you do |
|---|---|
| Explicit mandate (scope `**Constraints:**`, or the engineer says so) | Honor it and carry it into the spec. Never offer it as an option again. |
| Decision a governing spec or `AGENTS.md` records | Reuse it, unless this request is about reopening it. |
| Convention the code already follows (ORM, error shape, folders, naming, serializer) | INFER and keep it, no question. |
| Business rule or user facing behavior, unknown and changing the result | ASK. Never invent it. |
| Architectural tradeoff (provider, pattern, boundary, consistency, anything hard to undo) | RECOMMEND one with a one line why, and ask. The engineer picks. |
| Routine detail with no convention yet | Settle it yourself, stated in the spec, or leave it to `/develop`. |
| Fact another system controls (a provider's header, field, status, retry rule) | VERIFY it in its documentation, contract or working integration code. None at hand → ask for it, or offer to look it up. Choosing an option does not make it true. This includes the limits of an outside value when they shape storage, uniqueness or precision (how long is an id you want as a unique key?): find out, leave it open, or choose a design that does not depend on it. |
| Evidence that contradicts itself | Show both sources with their paths and ask which stands. |

**The test for asking:** would a different answer change what a user sees, a contract, stored data, security, running cost, or something hard to undo? Yes and nothing settles it → ask, however small it looks. No → do not ask. A preference mentioned in passing is not a mandate; say when you are treating it as one or the other.

**Ready to build?** For every input or capability a task needs that the project does not have yet:
- **Decided, not delivered** (credentials for the chosen provider, an endpoint, a DBA's deployment, the logo) is a *prerequisite*: list it in `## Follow-up` with its owner and the task that needs it. Everything else can start.
- **Not decided, or an external fact not verified** is an *open decision*. Settle it in the interview. The engineer may defer it, and may still accept the spec, but then say so before they accept, write `Open decision: <what>, blocks <tasks>` in `## Follow-up`, and mark those tasks `(waits on: <what>)`. A marked task is not ready, and an open decision is never written as an assumption, a prerequisite or a fact. Tasks that do not need it stay ready: a Facade on an agreed mock contract does not wait for the live provider.
- **Ready beside something open.** A task is ready only when neither it nor any task it needs waits on an open decision, so a mark passes on to every task that depends on a marked one. When a ready task sits next to an open decision, write its edges into the task: what it does now, on which inputs and where they come from, what it leaves out and which task picks that up, and what shows it is finished. Two fair readings, one of which needs the open answer → not ready yet. A stand in (a test identity, a stub signature check, payment records matched in the test data), only where the real thing is missing, also says what it accepts and returns, what it does not prove, and what keeps it out of production.
- **Part of a criterion is not the criterion.** Such a task `covers <which part> of **AC-N**`. Only the task that runs the real thing across the real boundary `satisfies` it: a mock that resets on reload never proves saving. Under Tracer Bullet this is preparation, and the first real thread through every boundary keeps its place and its mark.

Never a neutral menu, never a silent decision on something that passes the test, and never a complete data model, full stack, or ready made acceptance criteria set bundled into one accept or change panel. Recommendations build on what the project runs (on a BaaS, prefer its auth and storage; reuse beats sprawl). Infer the platform, never assume web.

## Artifact ownership

Spec files, created or updated by this skill only (one exception: `/develop`'s `Assumed` stub), plus any evidence it produces (inventories, audits), which lives in the spec's `rationale.md` or inline, never in `docs/scope/`.

- **Location mirrors the feature's scope file directory** (`$SPEC_DIR`). `docs/scope/` → `docs/specs/`; `docs/scope/<x>/` → `docs/specs/<x>/` (`<x>`: a product, `_root`, or a workspace in an existing per workspace layout). No scope row → the product's (`docs/specs/`, or `docs/specs/<product>/` when the repo holds several), `docs/specs/_root/` for a repo wide one. Numbering is per location.
- **One feature, one spec, one lifecycle**, however many workspaces it spans. Never split it into frontend, API, database and worker specs or scope rows.
- **Shape = decision size.** Default: one file `$SPEC_DIR/NNNN-title.md`, everything inline. An umbrella (two or more related sub decisions), a heavy or foundational decision, or one that warrants a `verify.md` uses a directory `$SPEC_DIR/NNNN-title/`, never doubled as `NNNN-title/NNNN-title.md`:
  - **`index.md`**: the build spec `/develop` reads. For an umbrella it opens with a `## Structure` manifest linking every child (one line each: what it is, which decision it supports) and holds any cross child contract.
  - **`rationale.md`**: the decision record `/develop` skips, plus bulky evidence under its own subheading. There is no `research/` folder.
  - Optional `verify.md`, and umbrella children as flat `NNNN-<child>.md`, each complete enough to build from with a short inline rationale. Promote a child to its own directory only when it grows heavy.
- **One narrow exception into the scope:** after Accept, link the matching feature and give it the ready to build shape (`internal/after-subagent.md`). Atomic tasks stay in the spec.

**Artifact base**: `docs/` or `.workflow/`, per *Project context* (paths here assume `docs/`).

---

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

The *Secrets* step in pre-flight is the full procedure for that last point.

## Portability (any OS, any agent)

Work may start in one agent and continue in another, so everything the next one needs is in the files, never only in the chat. Use the capability; these are its names:

| Capability | Claude Code | Codex | Missing |
|---|---|---|---|
| Run a skill | `/develop` | `$develop` | Name the skill in words |
| Ask with options | `AskUserQuestion` | Its question tool, in modes that have one | Plain text, same options, a free text one last, then wait |
| Read only code helper | `scout` | `explorer` | A general read only subagent, else inline |
| Read only web helper | `researcher` | A subagent with web search | Inline, else from knowledge, saying so |
| Project skills folder | `.claude/skills/` | `.agents/skills/` | The folder your agent reads |
| Add an MCP server (the engineer does it) | `claude mcp add` | `codex mcp add` | Its settings |
| Fresh session | `/clear` | `/clear` or `/new` | A new chat |

In files, always write commands as `/develop <feature>`: every skill finds scope boxes by that text, whichever agent runs. In chat, use the form of the agent you are.

- `git` is the only required CLI, and even it may have no remote (skip the freshness check). Use your agent's own file tools to list, search, read and write.
- Bundled files are relative to this skill's folder; resolve it to an absolute path. Read each only at the step that names it.
- No way to get an answer at all → nothing is accepted, so no scope row, manifest or existing spec changes. Create or supersede: write the new file as a draft, with what is unanswered at the top of `## Follow-up`. Update or ratify: edit nothing and give the pending changes in your reply. Say it is not accepted.

## Execution

### Step 0: Topic check (before pre-flight)

If no design topic was provided (`/architect` with no argument or an empty description), stop and ask before doing anything else:

"What design decision do you want to work through? Describe the feature, system, or choice you need to design in one or two sentences."

Wait for the answer; use it as the design topic.

---

### Pre-flight (main model)

**Freshness (teams).** `git fetch` quietly, pick the base branch (`main` if it exists, else `master`), count commits behind with `git rev-list --count HEAD..origin/<base>`. If >0, warn "pull first" (a teammate may have added specs or changed this feature). No remote or offline → skip silently.

**Secrets: before you open, search or delegate anything.** Listing paths is always safe; showing contents is not, and whatever a command prints is already exposed.
- **Files that hold values** (`.env*`, `appsettings*.json`, `local.settings.json`, `NuGet.config`, `.npmrc`, compose and CI files, their equivalents elsewhere): keep them out of bulk reads and broad searches. Prefer a template. Otherwise print key names only, cut at the `=` or `:` (`grep -noE '"[^"]+" *:' appsettings.json`), then only the value of a named key you know is harmless and need (an authority, an image, a pipeline step), never a line or section around it: one line can hold several values. Never open a private key or certificate.
- **Context, specs and other docs** (`AGENTS.md` and every file it or a `CLAUDE.md` imports) can hold them. Before the first read, find the lines that hold something shaped like a value, and let only their numbers out:
  ```sh
  P='(passw(or)?d|pwd|secret|(api|access|account)[ _-]?key([ _-]?id)?)[a-z0-9_]*([^a-z0-9(]*[:=]|[^a-z0-9(]+(is +)?[^ ]*[0-9])|token(_[a-z0-9_]+)?[^a-z0-9(]*[:=]|(api|access|auth) ?token +(is +)?[^ ]*[0-9]|authorization[^a-z0-9]*[:=]|(bearer|basic) +([^ ]*[0-9_=]|[^ ]{16})|://[^ ]*@|eyJ[a-z0-9_-]{10}|private key'
  grep -niE "$P" "$FILE" | cut -d: -f1             # never the match itself
  sed -nE "${N}s#($P).*#[hidden]#Ip" "$FILE"       # line N, up to where the first value starts
  ```
  No `grep` or `sed` → any search that returns only positions or a count, never one that shows the line (PowerShell: `(Select-String $P $FILE).LineNumber`), for the same shapes: a key name with a value after it, any Authorization assignment regardless of scheme, access key IDs, a URL with anything before an `@`, a token prefix, a private key. A helper without one gets the line numbers to skip.
  - **Every other line reads normally.** A word is not a secret: `StaffSession.GetToken()`, "design tokens", "validates bearer tokens", `Sms:ApiKey` are facts you need.
  - **A hit line** is never printed whole. Read the part before the value. For the rest, ask yes or no about a name you expect (`grep -c 'PayrollExporter'`), or find the same fact in the code or another spec. A key with nothing after it, or a private key, also hides the lines its value runs onto.
  - The scan knows common shapes, not every secret. A value you notice anyway gets the same care.
- **No secret value, not even shortened, goes anywhere**: tool output, chat, spec, cache, query, brief. Write the key, `ConnectionStrings:Default`. Private package names, feed URLs and internal hostnames also stay out of queries and caches. Cannot tell without printing it → treat it as secret.
- **Found one?** Name the file and key, leave the file alone and carry on. What you could not read is *not established*, never "does not exist": say which fact is missing and ask for that fact, never for the credential. What your agent loaded by itself before this skill started is outside your control; do not repeat it.

**Scope row.** Resolve the product from the engineer's words, then code pointers, then paths. Scan filenames and headings under the scope base (product, `_root`, legacy workspace folders); ask if matches stay ambiguous. Read only the selected header (`scope.md`, or its epic index) and the matching feature: status, approach and tier tags, intent, `Done when:` seeds. The header's `**Constraints:**` are mandates. No matching row → standalone; do not create a row here.

**Specs.** Resolve `$SPEC_DIR` (create it with your write tool when you first write) and list its `NNNN-*` files and directories.
- *Next number*: highest + 1, zero padded to 4 digits, `0001` if none; an umbrella directory counts as one. List again right before writing and bump on a collision. Never overwrite a spec. Slug: `kebab-case`, max 5 words, no articles.
- *Related*: read title lines first, then the first 20 lines of the few that plausibly overlap. `Superseded by` → follow to the replacement. A file marked `Not adopted`, or a child its umbrella's manifest does not list, governs nothing. Never treat another product's spec as governing.
- *Child of an umbrella*: a sub decision of an existing umbrella goes inside it as the next `NNNN-child.md`, and into its manifest on Accept. Say where it is going.
- *Overlap*: an existing spec covers the same decision and the request does not say which operation it wants → panel: "I found an existing spec that may overlap: `[path]`, [title]. How should I treat this?" with **New decision** · **Update it in place** · **Supersede it**. Recommend Update when the decision stands and details change, Supersede when the decision itself is overturned, New when it is only adjacent. Its status is `Assumed` → no panel, this is a ratify.

**Evidence about the system**, cheapest first, stopping once the topic's decisions are covered:
1. The context files for the root and each area or workspace this topic touches, per *Project context*.
2. Manifests, entry points and contracts of those workspaces only. JavaScript: `package.json`, workspace and framework config. .NET: `*.sln`/`*.slnx`, `*.csproj`/`*.fsproj` (SDK, `OutputType`, `TargetFramework(s)`, `ProjectReference`, `PackageReference`), `Directory.Build.*`, `Directory.Packages.props`, `Program.cs`/`Startup.cs` (registration, endpoints, hosted services); `global.json` picks the SDK that builds, `TargetFramework` what the app runs on. Others: their equivalents. Also OpenAPI, GraphQL, proto or event schemas, migrations, CI (`.github/workflows/`, `azure-pipelines.yml`), Docker and compose.
3. The few source files the decision depends on, through a `scout` when that is a lot of reading.

- **Missing context files do not mean an empty repo.** Look for source in any language before calling a project new.
- **Claim only what code shows.** A package or project count is not a pattern: a mediator package is not CQRS, an ORM is not a repository layer, four projects are not Clean Architecture until the references point inward. Several manifests, solutions or services are not several products.
- **Skip** `node_modules`, `.git`, `.next`, `dist`, `build`, `.vs`, `TestResults`, `bin`/`obj` beside a .NET project, and vendored or generated code.

**Build approach for this feature.** Its row's `Approach` override, else the product header, else root `AGENTS.md`; none recorded → note the assumption and prefer end to end Tracer Bullet slices for production work. It orders the `## Build plan` for real, never as a label:
- **Tracer Bullet**: one thin real thread through every boundary the feature crosses, proven, then thickened.
- **Skateboard**: the thinnest usable whole first, then grown.
- **Facade**: UI and mock contracts first (stubs labelled as stubs), persistence and live integration deferred to later tasks.
- **Journey**: one user or business path finished, every state included, before the next.
- A project specific variant: reason from its stated principle.

**Community skills** come from the `## Agent skills` section of root and nested `AGENTS.md`, never a hardcoded name table. Pick only those relevant to this feature and open one on demand while writing, only if it shapes the decision. Installed and relevant but not listed there → use it and flag it in `## Follow-up`. Listed but not on disk where your agent reads it → you do not have it: rely on the convention the files state, and say so when it matters. The same goes for a server recorded as connected for another agent. Workflow skills (`audit`, `architect`, `scope`, `develop`, `check`, `test`, `document`, `debug`, `sync`) are never community skills.

---

### Scope validation, framing, and staged design conversation

For create, supersede and ratify this is a hard gate: **read `internal/design-conversation.md` in full before you ask the engineer a single design question, and follow it.** *Asks vs acts* is the sorting rule, not the protocol.

For an update, read it only when the change touches a material point (a requirement, contract, data, security or architecture consequence), and run just the stages that point belongs to. Everything else in the spec stays confirmed.

### Write the spec (main thread)

After the conversation, read three files now, not earlier: `agent-prompt.md` (persona, rules, report format), `spec-template.md` (sections), and the one mode file: `agent-modes/feature.md`, `agent-modes/architecture.md`, `agent-modes/enhancement.md` or `agent-modes/cross-cutting.md`. Follow all three and write the file yourself.

### After the spec is written

Read `internal/after-subagent.md` and follow it for the self check, the optional cross check, confirmation, scope linking, status and the closing summary. Do not read it before you write the spec.

### Update, supersede, ratify

- **Update.** Read the spec in full. Work out the exact changes and hold them: the file is edited only on Accept. Keep every unchanged decision, `AC-N` number, ticked task and evidence note. A new criterion takes the next free number; a dropped one stays as `AC-N (withdrawn): why`. Work the change adds is a new unticked task, never an edit to a ticked one. The status follows the table above. Running the same update again changes nothing.
- **Supersede.** Read the old spec in full and write the replacement as a new `Proposed` file. The old spec, its status, its `verify.md` and every link to it stay untouched and governing until Accept. In `## Context`, say what it replaces with a link, which decisions carry over, and which recorded evidence no longer applies.
- **Ratify.** The stub's `## Owed decision`, `## Assumption built on` and `## Code area` say what was decided provisionally and where. Read that code, run the conversation anchored to what was built, then:
  - *The assumption holds* → on Accept, fill in the real sections in the same file, keep the assumption as one line of history in `## Context`, remove the stub's `## Ratify` section. A task the code already covers says so (`already in <path>`): ticked when the row is `done`, because the engineer accepted that work, otherwise left for `/develop` to confirm.
  - *The assumption was wrong* → supersede it. The new `## Build plan` holds the corrective work, starting from the code that exists. Say plainly that the current build rests on a wrong assumption.

  Not accepted → the stub stays exactly as it was, still `Assumed`.

---

## Reference files

- Design conversation: `internal/design-conversation.md` (create, supersede, ratify; the relevant stages for a material update)
- Agent Skill & MCP offer: `internal/tool-discovery.md` (only when the conversation settles a new tool)
- Spec writing rules, sections, mode: `agent-prompt.md`, `spec-template.md`, one of `agent-modes/*.md` (at write time)
- Completion flow: `internal/after-subagent.md` (after the spec is written)
