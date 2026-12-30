# Engineering Workflow Skills

> A fork of [jsmastery-pro/skills](https://github.com/jsmastery-pro/skills) by JavaScript Mastery (MIT). `scope`, `audit` and `architect` are extended here for full stack and .NET projects, and written to hand work over between Claude Code and Codex.
A set of [Agent Skills](https://agentskills.io) that take a change from a vague idea to shipped, verified, documented code, for any AI coding agent. One skill per phase. Run only the ones a change needs, in any order.

The state lives in files (a scope, specs, AGENTS.md, tests), not in a chat session. So work survives across sessions, picks up where it left off, and works for a whole team.

```
idea → /scope → /audit → /architect → /develop → /check verify → /test → /check review → /document → /sync
```

Run `/debug` anytime something breaks. Run a bare `/scope` anytime to see where things stand.

> 📖 **Want the full picture?** Read the **[Workflow Guide](docs/workflow-guide.md)** — a plain-language walkthrough of every skill, the files that carry the work, who owns what, and one idea followed all the way from scope to shipped.

## The skills

| Skill | What it does |
|---|---|
| `scope` | Turns a product idea into a living, coarse scope and keeps it current as you ship. |
| `audit` | Writes the AGENTS.md context files every other skill reads. |
| `architect` | Makes a load bearing decision and writes it as a build spec in `docs/specs/`. |
| `develop` | Builds a feature, UI or backend, from its spec. Gates to `/architect` if a decision is owed. |
| `check` | Confirms a change before merge. `/check verify` runs the real app; `/check review` reads the change with fresh eyes, on a second model where your agent can. |
| `test` | Writes a test suite for the code you just changed. |
| `document` | Writes the PR text, changelog, release note, or postmortem from the real diff. |
| `sync` | Keeps AGENTS.md, the scope, and spec statuses current after a change. |
| `debug` | Finds and fixes the root cause of a bug, then hands a regression test to `/test`. |

Hardening (systems level failure mode analysis) is temporarily removed and will return as a system design specialization.

## Install

Uses [npx skills](https://github.com/vercel-labs/skills), which needs Node.js 22.20 or later. Run it from your project's root folder and install per project (`-p`), so everyone on the project, in either agent, works from the same version.

```bash
# The complete suite, for Claude Code and Codex
npx skills@latest add abdullah415/Agentic-skills -p --skill "*" -a claude-code -a codex

# Claude Code only
npx skills@latest add abdullah415/Agentic-skills -p --skill "*" -a claude-code

# Codex only
npx skills@latest add abdullah415/Agentic-skills -p --skill "*" -a codex

# Only the skills you name
npx skills@latest add abdullah415/Agentic-skills -p --skill scope --skill audit --skill architect -a claude-code -a codex
```

In a terminal, leave out `--skill` to pick from a list (when a coding agent runs the command, leaving it out installs everything). Add `--list` to see the skills without installing anything.

| Installed for | Where the files land |
|---|---|
| Claude Code | `.claude/skills/<name>/` |
| Codex | `.agents/skills/<name>/` |
| Both | Real files in `.agents/skills/<name>/`, and a link to them in `.claude/skills/<name>/` (a directory junction on Windows, a copy if linking fails). `--copy` writes two real copies instead, the safer choice when you commit the folders and some of the team is on Windows. |

The installer also writes `skills-lock.json` in the folder you ran it from. It records which repository each project skill came from. Commit it with the skills folders to share the workflow with your team.

Other [Agent Skills clients](https://agentskills.io/clients) (Cursor, Gemini CLI and more) work too: pass their name to `-a`.

### Run a skill

| | Claude Code | Codex |
|---|---|---|
| Plan | `/scope` | `$scope` |
| Audit one area | `/audit backend` | `$audit backend` |
| Design a feature | `/architect article-editor` | `$architect article-editor` |
| Fresh session | `/clear` | `/clear` or `/new` |

In another client, use its own way to call a skill, or name the skill in your message. This guide writes the slash form. So do the scope and spec files, always, whichever agent wrote them: every skill finds its next step by that text, so do not change `/develop` to `$develop` in a file.

### Update

```bash
npx skills@latest check -p     # what is outdated or edited locally, changes nothing
npx skills@latest update -p    # refresh this project's skills, and only those
```

`update` follows the repository recorded in `skills-lock.json`. Two cases need the `add` command again instead, with every agent you use:

- **You installed from the original repository before.** `update` would keep fetching the original. Running `add abdullah415/Agentic-skills` replaces the skills of the same name and records this fork.
- **You installed for each agent separately.** The two folders are then separate copies, and `update` may refresh only the one in `.agents/skills/`.

Both commands replace the skill's folder, so commit first if you edited it.

**Updating just one client?** Check both paths first, including links or Windows junctions on parent folders. If Claude Code links to the Codex folder, targeting Codex alone can update both. Targeting Claude Code alone can replace its link with a separate copy. On Windows, if `.claude/skills` is a junction to `.agents/skills`, an update targeting only Claude Code can also change the Codex copy. Confirm the intended effect before proceeding and check both paths afterward. Use the same checks before replacing an extension.

### Check which copy is running

An older personal copy can be the one that runs, even with this fork installed in the project. These are four different facts, and each one only proves itself:

| Fact | How to check |
|---|---|
| **On disk** | Look in every place below. |
| **Listed by the installer**, with its source | `npx skills@latest list -p --json`, then the same with `-g` for personal ones. Read `source` and `path`. A skill this tool did not install shows no source. It prints one row per name, so two separate copies in one project look like one. |
| **Found by the agent** | `/skills` in Claude Code or in the Codex CLI. |
| **Selected and loaded** | Run the skill in a fresh session, then ask: "Which SKILL.md file did you load? Give its full path." Compare that path with the one you expect. |

| Place | Claude Code | Codex |
|---|---|---|
| Project | `.claude/skills/`, from the folder you start in up to the repository root | `.agents/skills/`, from the folder you start in up to the repository root |
| Nested, below where you start | Loads once it works on files there, as `/apps/web:audit` if the name is taken | Not scanned, unless you start in there |
| Personal | `~/.claude/skills/` | `~/.agents/skills/` |
| Managed | Your organization's managed settings folder | `/etc/codex/skills` |
| Plugin | Kept apart, as `/plugin-name:audit` | Plugins can bring skills too, check the path in `/skills` |
| **Same name twice** | **Managed beats personal, and personal beats project** | **Not merged.** Both can be listed, so pick by path. |

To see whether a file is this fork's version, look for the marker its four extended skills carry. No match means an older or original copy:

```bash
# macOS, Linux, Git Bash
grep -l "PROJECT-CONTEXT:START" .claude/skills/*/SKILL.md .agents/skills/*/SKILL.md ~/.claude/skills/*/SKILL.md ~/.agents/skills/*/SKILL.md

# PowerShell
Select-String -List "PROJECT-CONTEXT:START" .claude/skills/*/SKILL.md, .agents/skills/*/SKILL.md, ~/.claude/skills/*/SKILL.md, ~/.agents/skills/*/SKILL.md | Select-Object Path
```

For an exact match, compare the folder with the project's copy (`git diff --no-index <one> <other>`). To see where a link points: `ls -l .claude/skills`, or `Get-Item .claude/skills/* | Select-Object Name, LinkType, Target`. A link that leaves the project is not the project's version.

**If two copies clash**, you decide. A personal copy serves all your projects, so each choice reaches further than this one:

- **Update the personal copy to this fork**: run the `add` command with `-g` instead of `-p`. All your projects then use it, but teammates do not get it from you.
- **Move the personal folder out of the skills directory**: the project copy runs, and you can move it back. Projects without their own copy lose the skill.
- **Remove it**: `npx skills@latest remove <name> -g -a claude-code`. Make sure no other project relies on it first.
- **Codex only, turn one copy off by path**: a `[[skills.config]]` entry with `path` and `enabled = false` in `~/.codex/config.toml`, then restart Codex.

Do not rename a skill to get around a clash, the skills refer to each other by name. Managed skills are your administrator's to change.

Both agents notice changed skill files on their own. If one does not, run `/reload-skills` in Claude Code, or restart Codex. A skill already loaded in a conversation keeps its old text, so start a fresh session after an update.

Each skill's instructions live in its `SKILL.md`, which is what every client reads. The `agents/openai.yaml` beside it is interface metadata only (the name, blurb, and opening prompt Codex shows in its agent picker); it carries no logic of its own.

### What works across agents today

`scope`, `audit`, `architect` and `develop` keep everything the next session needs in project files, so you can start in one agent and continue in the other. Both `/check` modes are written to the same rules. A review records which revision it read, who reviewed it and how independent that was, so a change written in one agent can be reviewed in the other. The other four skills are unchanged from the original in this respect: they run, and their frontend support is intact, but they have not been reviewed yet for switching agents or for mixed .NET repositories (see the known gap under `test` below).

## Where to start

**New product (greenfield):** `/scope` the idea, then `/architect` the stack, then scaffold the project, then `/audit` to seed AGENTS.md from the real project, then the feature loop. The stack is decided and the project scaffolded before `/audit` runs, so it reads a real project, not an empty one.

**Existing codebase (brownfield):** `/audit` first so every skill understands your project, then `/scope` the next slice on top of what exists, then the feature loop.

**Any single change:** run only what it needs. A bug goes straight to `/debug`. A small change can be `/develop` then `/check verify`.

**Monorepo:** one scope per product, even across a frontend, APIs and services. Each workspace uses its own stack and commands, inheriting shared conventions and applying nested `AGENTS.md` where present.

### The feature loop

```
/architect → /develop → /check verify → /test → /check review → /document → /sync
```

At the end of `/scope` you also pick a **workflow depth** for the project (override per feature anytime): `Prototype` (just `/develop`, self-checked, for throwaway work), `Alpha` (adds `/check verify`), `Beta` (adds `/test`), or `GA` (adds a fresh-model `/check review` and `/document`). The depth is a *suggested* checking tail after `/develop`, never a track you're locked onto: you're in charge, you run or skip any step and mark a feature `done` when you decide it is. The one thing the workflow asks — at every depth — is that a load-bearing decision gets written down (`/architect`), not that any check be run.

`/scope` fixes what to build. `/architect` designs how, as a spec whose acceptance criteria are the contract; every later step traces back to that contract. `/develop` gates on the spec: if building would mean inventing an undecided design, provider, or data model, it stops and routes you to `/architect`. You can override and build anyway, but the override is not free: the assumption is recorded as an `Assumed` spec in `docs/specs/` and flagged on the feature until `/architect` ratifies it. The flag doesn't block you from marking `done` — it's a standing reminder that a decision still owes ratification, so it never gets silently lost in chat.

The gate is layered, not magic: `/architect` names the source of every value a feature must produce (so gaps surface at design time), `/develop` checks that coverage again before building, and at Beta+ `/architect` recommends running an independent cross-model critic over the spec for decisions it never settled (you decide, and you decide on any gaps it finds). It's a strong, defense-in-depth gate that catches the vast majority — not an absolute guarantee, no prompt can be. Behavioral correctness is caught by the `/check verify` and `/test` layers.

## What gets written, and where

| Artifact | Path | Owner |
|---|---|---|
| Scope | `docs/scope/` | scope |
| Specs | `docs/specs/` | architect |
| Context files | AGENTS.md (plus a thin CLAUDE.md pointer) | audit, kept current by sync |
| Design system | `design.md` (art direction; token values live in CSS) | develop |
| Review findings | `docs/reviews/` | check |
| Tests | your test dirs | test |
| App code | your source tree | develop |
| Human docs | PR body, CHANGELOG.md, `docs/releases/`, `docs/postmortems/` | document |

If `docs/` is a published docs site, these move to `.workflow/` so they do not ship with your site. Because state lives in files, each skill suggests a fresh session at handoffs, so the next one, in either agent, reads from disk again and long chats do not pile up cost.

## Skill reference

For each skill: what it does, and when to run it.

**scope**: Turns an idea into a living, coarse plan of what to build, in order.
When: to start a new product or plan the next slice. Greenfield: run it first. Brownfield: it enrolls what already exists, then plans the new work. Monorepo: writes one scope per product, not per workspace.

**audit**: Writes the AGENTS.md context files that give every skill your project's stack, commands, and conventions.
When: brownfield, run it first. Greenfield, run it after the stack is chosen and the project is scaffolded. Monorepo: records shared conventions at the root and local differences in nested AGENTS.md files where needed.

**architect**: Runs a deep design conversation and writes the decision as a build spec.
When: a load bearing choice is unmade (a stack, a data model, a provider, a page design), or `/develop` says a decision is owed. Greenfield: it decides the stack first. Monorepo: reads each touched workspace's stack.

**develop**: Builds a feature, UI or backend, from its spec, and advances the scope. It looks at what the task changes, so a frontend only product, a backend only one and a full stack one each get just the guidance they need. Backend work can be an API, a worker, a scheduled job, a message consumer, an import, an export, a command line tool or a library, on any stack, with extra guidance for .NET. UI work starts from Figma, an image, your existing design, or a direction it derives with you. It also scaffolds the project from the stack decision and installs the tooling `/audit` recorded (`/develop tooling`). It writes migrations, and runs them only on a database you approved: when a DBA or a pipeline deploys, it hands over the files and keeps the rest open. It asks the same way before anything that would send real mail, charge a card or touch a shared queue.
When: after the decision exists. It gates to `/architect` if a design is owed. Monorepo: builds inside each workspace the feature touches, using its commands, and checks that both sides of a contract agree.

**check**: Confirms a change before merge, in two modes.
When: `/check verify` after `/develop` to run the real app and prove the feature works against the spec; `/check review` before a PR for a senior review of a feature, a PR or your local changes. It uses a different model than wrote the code where your agent can, and tells you when it could not. It only reads: it runs no code, tests or builds. Any project type, with a frontend, a backend or both.

**test**: Writes a senior test suite for your uncommitted change and saves your framework choice.
When: after building a feature or fixing a bug. Monorepo: resolves the framework per package. Known gap (deferred to a dedicated review of `test`): packages are found through `package.json` and JavaScript tooling, so a .NET or other non JavaScript workspace in a mixed repo is not yet supported.

**document**: Writes the human facing prose (PR, changelog, release note, postmortem) from the real diff.
When: a finished change needs writing up. Any project type.

**sync**: Reconciles AGENTS.md, the scope, and spec statuses to what the repo now shows.
When: the last step around merge. Monorepo: reconciles the product's scope (or the workspace's, in an existing per workspace layout).

**debug**: Runs a disciplined root cause loop and hands a regression test to `/test`.
When: anytime something is failing, throwing, or behaving wrong. Not tied to project type.

## Learn more

The **[Workflow Guide](docs/workflow-guide.md)** is the deep dive: how the scope, specs, AGENTS.md, and design system live and who is allowed to change them; the acceptance-criteria thread that ties every stage together; a full worked example from idea to shipped; the debug loop; and how the same flow runs on an existing codebase and in a monorepo.

---

Built with the [Agent Skills](https://agentskills.io) open format.
