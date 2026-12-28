# Develop: tooling

Read this to install the tooling `/audit` recorded. It replaces Steps 0 to 4 and needs no spec: the recorded choice is the decision. What you may write and the evidence note: *Artifact ownership* in `SKILL.md`.

## 1. Which records count

- **Records** are the lines under `## Tooling` in root `AGENTS.md` and in the workspace files it points to. Shared choices live at root, workspace choices in the workspace file, and the nearest one wins for its workspace.
- **A workspace was named** → only its lines. Shared root tooling (hooks, CI, repo wide formatting) and other workspaces stay as they are: report what is still open there. **Nothing named** → every workspace of the product, plus the shared lines.
- **No record** → a tool the engineer names in this request is itself the choice. Otherwise suggest `/audit` and stop.
- **No scaffold yet** (no manifest or solution) → the scaffold step comes first.

## 2. What each line means

Compare every line with the real config, manifests and scripts before you change anything:

| Line | Do |
|---|---|
| `configured` | Leave it. It is missing or clearly different on disk → report the mismatch and ask. Don't reinstall on your own |
| `install`, missing or partly there | Apply exactly that choice, only the missing part |
| `install`, already there and matching | Change nothing, reinstall nothing. Run its check (section 4) unless a current evidence note shows it ran on this config |
| `install`, there but different | Show both and ask. Never overwrite it |
| `deferred`, `declined` | Skip. The line stays |
| `undecided` | Skip and report. Ask only when an approved line cannot be set up without it |
| Testing, any wording: `chosen, not set up yet`, or an older `Vitest: install`, `xUnit: install`, `Playwright: install` | Never set up here. `/test` owns the runner and its libraries. An older `install` line → say the record is outdated, leave it as it is, point to `/test` |

An `install` approves that tool, its config and scripts, and the packages it needs to work on this stack (a framework's ESLint config). Anything further → ask.

## 3. Apply

- **Extend, don't replace.** Existing config → add the chosen setting, keep the rest. It contradicts an existing rule → show both and ask. Use the workspace's own package manager, scripts and version management (`Directory.Packages.props` where it is used).
- **Frontend and JavaScript**: ESLint, Prettier, `tsconfig` strictness, `package.json` scripts, the framework's own tools.
- **.NET**: `.editorconfig`, `<Nullable>`, `<TreatWarningsAsErrors>`, analyzer level, `dotnet format`. Put a property where the solution already keeps it (`Directory.Build.props` or the `.csproj`); a new repo wide props file reaches every project below it, so only when the choice covers all of them.
- **No Node in a repo that has none**, unless the line names a Node tool (Husky). Tooling is not the place for a new architecture, library or project.
- **Commit checks**: extend the hook system that is there (`core.hooksPath`, Husky, lefthook, `pre-commit`), never add a second one. No git repo → leave it pending.
- **CI**: extend the existing workflow. Only commands that exist here, no deploy step, no secret values. Tests join once `/test` set up the runner.
- **Existing code that fails the new rule** is not yours to fix or reformat here. Don't loosen the rule either: report the count and ask.

## 4. Prove it

Run each tool with the project's own command: lint, format check, typecheck or build, the hook's command directly (no test commit). Separate "the tool does not run" (failed) from "the tool runs and finds problems in existing code" (configured, with findings).

## 5. Record and report

- Exclude test runners. Keep existing ticks. Tick `Install the tooling` only when at least one install was approved, the run covers the whole product, every approved `install` line including shared ones is in place and ran, and nothing is pending or failed.
- No approved installs across the product → leave an open box unticked and note why nothing ran. If the choices are settled, offer to skip the open step. Record a skip only on the engineer's yes.
- Update the evidence note per workspace. Replace only the entries you checked. A `planned` feature → `in-progress`, `done` stays `done`. Both boxes ticked → offer `done`.
- `AGENTS.md` stays as it is. For each `install` line that is now true, give the engineer the exact line to put there, in their file: `- TypeScript strict: configured, keep`. An old line does no harm: this skill and `/audit` go by the config and the evidence note.
- **Next**: the `/audit` box still open although its choices are recorded → `/scope` to reconcile it. Otherwise suggest the next actionable box. No approved installs → never suggest repeating this run.

```
**Tooling for <workspaces>: <N> configured, <what ran and its result>.**
Next: <see above>
Configured: <…> · Pending: <what, waits on whom> · Skipped: <deferred, declined, undecided, test runner → /test> · Failed: <what, error> · Outdated in `AGENTS.md`: <file: exact new line>   (omit empty ones)
```
