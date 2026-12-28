# Develop: scaffold

Read this to create a project, or a workspace missing from one. It replaces Steps 0 to 4. What you may write and the evidence note: *Artifact ownership* in `SKILL.md`. **Create nothing before section 4.**

## 1. The decision

The spec with `## Proposed stack` that the stack feature links, in the state table of `SKILL.md` Step 0. It is decision only: never ask it for acceptance criteria or a build plan. An umbrella → its index plus the child covering this workspace. No spec, but `AGENTS.md` or the existing solution already settles the stack (one more project in a .NET solution) → that governs.

Nothing settles it → the decision panel of `SKILL.md` Step 0, with `/architect stack & architecture`. A layer under **Not decided yet** that this scaffold needs → ask, never pick. One it does not need → leave it out and say so.

## 2. What exists, what is missing

List the tracked, untracked and relevant ignored files, manifests, lockfiles, solutions and workspace config. Then:

| You find | Create |
|---|---|
| Nothing but docs and context files | The workspaces the first agreed slice needs |
| A frontend, no backend (or the reverse) | Nothing for the other side, unless the decision or the request asks for it: one side can be the whole product. Asked for → only the missing side, beside it. The existing app's files, package manager and lockfile stay as they are |
| A .NET solution that needs a project | That project from its template, added to the solution (`dotnet sln <solution> add <project>`), with only the references the decision names |
| Several workspaces, some scaffolded | Only the missing ones, registered in the existing workspace config |
| A partial or interrupted scaffold | Compare it with what the initializer produces and add what is missing. Don't rerun over it. A file you can't explain is the engineer's |
| Everything already there | Nothing. It may never have been built: section 5 decides, not the files |

- **Boundary**: the selected product only, and only what the first slice under the build approach needs. Later services wait for their feature: name them in the report. A separate repository per service is a boundary the decision must state: work only in the one asked for.
- **Ask first** when a target folder already holds something else, the layout or project names are not settled, the decision contradicts the code, or an existing file has to change beyond registering the new project (solution, workspace config). Otherwise state the plan (folders, commands) and go on.
- `docs/` as a published site stays untouched; workflow files are then in `.workflow/`.

## 3. Tools

Check what the plan needs: runtime and SDK versions against the decision (`node --version`; `dotnet --list-sdks` against `global.json` and the target framework), the package manager (lockfile, then the `packageManager` field, then the decision), access to the package source. Missing → name it, install nothing globally, create only the workspaces whose tools are there (no generic stand in for the rest), leave the box open.

## 4. Create

- **Use the framework's own initializer** for the stack the decision names, with explicit options instead of prompts.
- **It wants an empty folder** → run it in a new temporary folder and move the result in file by file. A file that exists on both sides → keep the existing one, show the difference and ask. Never a `--force` or overwrite option unless the engineer approved the exact files.
- **Git.** Inside an existing repository → use the initializer's no git option (`--disable-git` for `create-next-app`). It made a nested `.git` anyway → remove it only when it was not there before your command and holds nothing but the initializer's own commit, else ask. No repository yet and integration on → keep the one the initializer creates, moved along with the project when it is relocated, else `flow/git.md`. No repository and no recorded choice (`/audit` usually comes later) → ask whether to keep the one the initializer makes (recommended). Integration `off`, or no answer → create none. Never touch existing history.
- **Dependencies**: framework, core runtime, and only what the first slice needs. NOT every library the spec names (email, monitoring, and so on): each later feature installs its own. Lint, format and strictness come via `/audit` and `/develop tooling`. Never switch the package manager.
- **Structure**: what the decision and the existing solution show, nothing on top. No Clean Architecture, DDD, CQRS, MediatR, repository layer, extra class libraries, Docker, database or auth provider unless the decision names it.
- **Config**: key names with empty or placeholder values, real ones in the project's secret store. Never a real value in a tracked file.

## 5. Prove it runs

Every workspace this scaffold asks for needs its own proof, **whoever created it**: you, another agent, or an earlier run that stopped. Also build an existing workspace whose shared files you touched. No others.

Reuse a check only when an evidence note says that check passed there and nothing it covers changed since (code, config, lockfile, shared files). No note, a failure, or an older state → run it now, even if you created nothing.

Build it. Then start it where the `Done when` asks for a boot. Read the startup code first: one that migrates, seeds or calls a live service follows *Database writes* and *Live effects* in `SKILL.md`. Stop what you started. Report each claim on its own: files exist · dependencies restored · builds · starts (only when seen) · live integrations, which stay unproven here.

## 6. Record and report

- Tick the scaffold box only when the requested structure exists and every required build (and start, where asked) has that proof. A check that failed or could not run leaves it open. Either way add the evidence note and fill `code in <path>`.
- A `planned` feature → `in-progress` (`done` stays `done`), linked spec `Proposed` → `In Progress`. All boxes ticked → offer `done`, which moves the spec to `Accepted`.

```
**Scaffolded <workspaces>: <what ran and its result>.**
Next: <the scope's next unticked box, usually /audit>
Heads up: <missing SDK or source · kept as it was · left for later features · needs your decision>   (omit if none)
```
