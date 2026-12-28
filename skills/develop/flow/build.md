# Develop: build flow (Steps 1-4, after the Step 0 spec gate passes)

Read this once the Step 0 gate in `SKILL.md` clears. What you may write, and the evidence note, are defined there (*Artifact ownership*). Guide paths (`ui-guide.md`, `logical-guide.md`, `logical/`, `checklist.md`) are relative to the develop skill folder, the parent of this `flow/` directory.

### Step 1: Classify the track

Classify **this task**, not the product or repository around it. Strongest evidence first: the engineer's request, the governing spec and the selected task, its deliverable and criteria, the project's structure, then single words.

| What the task changes | Track |
|---|---|
| Only what people see and operate: a component, page, layout, styling, client state, browser storage, a screen on data that already exists | **UI** → `ui-guide.md` |
| Nothing rendered: an API, worker, job, message consumer, webhook, import, export, command line tool, library, calculation, data, integration | **Logical** → `logical-guide.md` |
| A screen and the server side behind it (sign in: pages + session logic; a Razor Page with a new operation) | **Both**: run each track for its part |

- Words mislead: a webhook that "updates dashboard data" is Logical, a component that shows API data is UI. Blazor, Razor Pages and Next.js hold both sides in one project, so go by what changes.
- A product with only a backend, or only a frontend, is complete. Don't report the other side as missing, or bring in a `design.md`, Node, a browser check, an endpoint or a database the deliverable does not need.
- Read only the guide of a track you run. Code or project files of a .NET project change, on either track → also `logical/dotnet.md`.
- Still ambiguous → ask once: "Is this the UI, the logic behind it, or both?"

### Step 2: Load the decision and conventions (both tracks)

Read:
1. **The governing spec** (state already settled in Step 0), build sections only: `## Requirements` (user stories + acceptance criteria `AC-1…`; the contract, and the source of the Step 4 verify steps), `## Decision`, the design section (`## Feature design` / `## Proposed stack` / `## Standard definition`), `## Build plan`, `## Migration plan`, `## Consequences`, `## Follow-up` (open decisions and prerequisites). Skip `## Context`, `## Options considered`, `## Rationale` and any `rationale.md` unless a constraint needs the reasoning. Umbrella → its `index.md` (`## Structure` maps the children, cross child contracts live there), then only the child this sub task touches (usually one, never all).
2. **The context files** of each touched area (*Project context*). They carry decisions synced from earlier features: don't ask again what's settled.
3. **`design.md`** (UI track only, when it exists): the art direction. `ui-guide.md` settles the source when it doesn't.
4. **The build approach**: the feature's `Approach` override, else the product's scope header, else root `AGENTS.md`. It governs *how you assemble* the slice (vertical end to end slice, thinnest usable whole, UI shell first prototype wired later, full user journey per phase), not *what* it contains, and the slice should visibly show it. None recorded → a coherent end to end slice, every layer the feature spans.
5. **Tool skills**: the spec's **Implementation skills** field and `AGENTS.md`'s `## Agent skills`. Open the `SKILL.md` of each one governing the code you're about to write, only those, and follow it. Not there for your agent → *Extensions* in `SKILL.md`.

**Monorepo: work inside each touched workspace.** Several workspaces (workspace configuration, project manifests, or application folders with their own configuration, e.g. `web/package.json` + `api/*.csproj`) → identify every one the sub task touches from code pointers, task paths or the Build plan's workspace tags. In each, read its context files (and `design.md` for UI work), then follow its stack, structure and conventions. The feature keeps its single scope row and lifecycle.

**Commands** (dev, build, lint, typecheck, test), in order: explicit spec instructions, the nearest `AGENTS.md`, configured scripts, task runners or orchestration, then the standard command the project configuration supports (`npm run build`, `dotnet build`). Repository level commands count when they cover the check; else run in the workspace, plus dependent workspaces when your change can break them. Still ambiguous → report the gap, don't guess.

**Precedence on conflict:** the spec wins for the feature it governs; `AGENTS.md` is the general convention and governs where the spec is silent. Flag the conflict ("spec <NNNN> diverges from `AGENTS.md` on X, `/sync` should reconcile").

**Spec completeness check (before any code, not partway).** Buildable specs only. Two passes:

1. **Sections present:** logical → data model, API surface (any kind of interface: HTTP, a job, a message, a command), security model, key invariants; UI → screens and their states. A field that says "None" with a reason is complete. Missing or placeholder → ask (panel below).
2. **Input coverage (catches the silent decision):** for each code path, every value it takes in, produces or displays for the ACs has a source named by the spec (input, DB column, derivation, prior decision, the **Value sourcing** table). No named source → a load bearing gap: ask, never fill it as "local wiring". Already listed as an open decision → don't ask again, it blocks its tasks (Step 3).

A gap → ask. **Load bearing** = data model, API surface, security model, provider, feature behavior, or an unnamed source for a required value. **Local detail** = something the spec already governs (pagination size, sort order, label):

- **question**: "The spec for this is missing `<section>`. How do you want to proceed?"
- **header**: "spec gap"
- **Load bearing** → `Update the spec first` (recommended: paste ready `/architect <feature>: fill in <section>`) · `Tell me the answer now` (persist it before building, below). Never offer `Use your best judgment` here.
- **Local detail** → the above two, plus `Use your best judgment` (proceed on a stated assumption, surfaced in the report).

**Persist a load bearing answer before building**, so it never stays only in chat: deliberated spec (`Proposed`/`In Progress`/`Accepted`) → route to `/architect <feature>: fill in <section>` and resume. `Assumed` → add it per `flow/records.md`, then build. No spec → a decision is owed after all: back to the Step 0 panel.

### Step 2.5: Explore before building (isolate the reading)

Tiny change in a known file, or a light fresh session → skip this. A large or monorepo repo, many files, an unfamiliar area → hand the reading to a read only code helper (*Portability* in `SKILL.md`). Add the spec's key interfaces to the brief, and ask for a compact map only (~1 to 2k tokens): files to create/edit (paths), patterns to match (`file:line`), symbols/types/helpers to reuse, gotchas. No file dumps.

### Step 2.6: Doc check (only when needed)

Only when you need the current usage of a tool the spec already decided and are unsure your knowledge is current. Brief the web helper (*Portability*) with the exact tools/versions and the one thing you need, and ask for a compact usage summary, never raw pages. Look up *how to use* the decided tool, never *whether*; if docs reveal it can't work, that's the "spec wrong" path (Step 3).

### Step 3: Resume, pick what is ready, then build

**Is the feature active?** `existing` (shipped before the workflow), `dropped` or `done` → don't build it automatically: say it's marked `<status>` and confirm reviving or changing it (possibly needing a spec).

**Task source.** The spec's `## Build plan` is the atomic checklist. The scope carries only the milestone rollup under `Build it: /develop <feature>`. No scope row → just the requested task. No Build plan → the scope boxes, else what the row's intent, `Done when` and the code show is left (confirm that reading).

**Resume from evidence, not from chat or ticks alone.** Compare tasks, evidence notes, code and git state (uncommitted work, branch, recent commits):

| You find | Do |
|---|---|
| Ticked, code there | Keep it. Recheck only on signs of a regression or when your task changes it |
| Ticked, code missing | Search for a move, then git history for a revert. Report which it was. It counts as not done, so its dependents wait. Rebuild or untick only once the engineer agrees |
| Unticked, partly built | Continue that code. Search for its classes, endpoints, components and migrations first, so nothing is made twice |
| Uncommitted changes | This feature's → continue them. Someone else's, or you can't tell → leave them alone and ask |

**Which tasks are ready.** Judge every unticked task in scope before editing code. The first unticked box is not automatically the next task:

1. **Waits on an open decision** → blocked: marked `(waits on: <what>)`, named by an `Open decision: … blocks <tasks>` line, or unmarked but impossible to build without choosing that answer. Never invent an answer or a substitute. The spec now answers it but the mark remains → show both and confirm first.
2. **Needs a prerequisite** (decided, not delivered: credentials, an environment, a DBA's deployment, assets; `Prerequisite: … needed by <task>`) → pending until it is there. Check whether it arrived. You may write the parts that don't need it, but the task stays unticked.
3. **Needs another task** (`needs task 2`, `needs tasks 2 and 3`, or it uses that task's output) → ready only when every one of them is done. This carries through the whole chain: whatever waits on a blocked task is blocked too.
4. **Everything else is ready.** Take ready tasks in list order, reordered only by a dependency, the build approach or the engineer. A blocked task earlier in the list does not hold up an independent later one, but where the spec says steps run in sequence, keep the sequence.
5. Unclear whether one task depends on another, and it matters for correctness → ask.

Stay inside the request: a named task or slice means only that one. It is blocked → say what blocks it and offer the ready work, never swap the target yourself. Its dependency is ready but undone → offer to build that first. A large repo → one sub task per run.

*Example.* 1 domain model · 2 authenticated saving (waits on: authentication contract) · 3 editor on the agreed local form contract · 4 connect editor and saving, needs tasks 2 and 3 · 5 verify saving, needs task 4 → build 1 and 3; 2, 4 and 5 stay unticked.

**Nothing is ready** → write no code, tick nothing. Report what is complete, each blocked task with its exact blocker and who acts next, and what becomes ready first after that. Suggest `/architect <feature>: <decision>` only for an open decision; a prerequisite goes to its owner.

**Start.** Say where you pick up: "4 of 10 done, task 5 waits on the auth contract, continuing with task 6." Set the feature to `in-progress` and the spec `Proposed` → `In Progress` (`Assumed` stays). Then gather any remaining inline answers (UI asset and design direction questions, an ambiguous business rule).

**Build the coherent slice the approach calls for; don't silently skip surface.** Cross check the tasks against `## Requirements` and the spec's API/UI surface: something required has no task → if the spec already settles it, build it within the closest task and report it, else *Missing work* in `SKILL.md`. Every `AC-N` is built, blocked with its reason, or deferred with the engineer's agreement.

Code is written inline on the main thread, even for a very large or multi file build; sequence it in ordered chunks, tick as each lands, `/compact` where it exists if it runs long.

- **Both tracks** → the order follows the build approach. Default (and for an end to end / tracer bullet slice): logical interface first so the UI binds to something real, then UI. Facade (UI shell first): UI on placeholder data first, wire the logical layer after.
- **A decided pattern swapped across many files**, on either track → the *Big rollout* section of `logical-guide.md`.

**Stand ins** (a mock, a test identity, a stub signature check) stay inside the limits the spec gives them and out of production paths.

**Spec wrong partway through the build → update the spec before patching; never silently diverge.** If building correctly means deviating from the spec (the data model can't hold, a criterion contradicts the API surface), STOP before coding the deviation, route to `/architect <feature>: <what the spec got wrong>`, resume once the spec reflects reality.

**A contract with another workspace, service or outside consumer**, when either side changes:
- Establish its owner, source of truth, known consumers and what must stay compatible, from the spec's **Contracts** and **Value sourcing**, else the project's OpenAPI file, schema, generated client or shared types.
- Compare what one side sends with what the other expects: names, required and null, enums, ids, dates and timezones, money, error shape, auth, version. Two green builds do not prove they agree: each side and the two running together are separate proofs.
- Generated files → change the source and run the project's generator, never edit them by hand. No new contract tool without a decision.
- A breaking change, or a consumer that needs edits outside the request → report the impact and ask before you widen the build. No caller found in this repository does not mean a published interface has none: name the consumers you could not check.

**Remove superseded code; old and new must not coexist.** A build that replaces an existing implementation includes the deletion: dead functions, unreachable branches, orphaned files, unused imports. Delete once the new code is in and typecheck is green (many call sites: only after the last one), then verify nothing references the old. Two exceptions stay in place:
- A compatibility window, feature flag or staged migration the spec or the project set → follow it, and put what is still to be removed, and on which condition, in the evidence note.
- An interface others may consume (a published API, event or package) → removing it is a breaking change, above.

**Check as you go.** The spec says how to verify (e.g. "`<pkgmgr> -F <pkg> typecheck` must pass after every sub task") → run exactly that after each sub task. Else run what this workspace really has: typecheck, build, lint, existing tests, a render, a safe app start. Don't assume a test suite, package manager or SDK exists, and don't set up a test runner (`/test` does). A check that failed or could not run is reported as that.

### Step 4: Update the scope and report

- **Tick a task when its own deliverable is verified**: files written, code present, its checks pass, its `Done when` holds. What the task names decides the proof: one that covers part of `AC-1` can be ticked while `AC-1` stays open until the task that `satisfies` it runs the real thing. A compile does not prove behavior, a render does not prove saving, a substitute does not prove the live integration, a test run that found zero tests proves nothing, a generated migration does not prove a deployed schema (`logical-guide.md` Phase 2). Database dependent behavior → it ran against an approved database, else leave it open and note what already works. Half done → unticked, feature stays `in-progress`, say what is missing and why.
- **Where**: atomic tasks in the spec; in the scope a milestone box when its spec tasks are done, `Build it` when all milestones are. Fill the pointer line (`code in <path>`): add each workspace path you touched, keep those listed. Add the evidence notes. No spec → tick its scope boxes directly. **Closing gate: report what you ticked in each file**, or say no scope row matched; never finish silently.
- **Offer `done`** once everything landed and self checked: mark it `done` now, or take the suggested next step first. No `Verify it`/`Test it` box (a foundation, or a `Prototype` build) → `done` is the natural next move; at `Alpha`/`Beta`/`GA` leave it `in-progress` by default. On their yes, set it and move the spec `In Progress` → `Accepted`. Tasks still blocked or criteria unproven → say so in the offer and keep them listed.
- **Emit verify steps, then ASK where they go (every run, never save automatically).** Derive concrete steps from the ACs, each tied to its `AC-N` and in the form this interface has (e.g. "visit `/signup` → sign up → expect redirect to `/auth/verify-email` → AC-1", or "deliver message 42 twice → one row → AC-3"). **Also one step per row of the spec's Value sourcing table**, especially the edge that breaks if the source is wrong (vary the input, timezone, locale, currency, or tenant and check the output). They are steps to run, not results: criteria that are still blocked say so. Then ask:
  - **question**: "Save these verify steps to the feature's `verify.md`, or just show them in this summary?"
  - **header**: "Save verify steps?"
  - **options**:
    1. `Save to verify.md`: "Recommended for data, auth, or higher risk features: a durable checklist `/check verify` can run and `/test` can later lock." → read `flow/records.md`. No governing spec → don't offer it, just show them.
    2. `Just show in summary`: "Keep them inline in this report only; don't write a file."
- Relay the track's `## Report`. Add what is blocked or unproven, on what, and who acts next.
- **Suggest the next step from the scope; make clear it is optional**, e.g. "Suggested next: `/check verify <feature>`, or mark it done and move to the next thing, your call." **This is the one rule for the `Next` line of every report.** It is this feature's **first unticked box** that can start and was not skipped by the engineer. Unticked boxes left but none can start → what they wait on and who acts, then the next feature with ready work. All ticked → the next feature, none left → `/scope`. Never present a stage as required, and never suggest a stage whose box is not on the feature.
  - **The spec is `Assumed`** → suggest ratification first: `/architect <feature>: ratify the assumed <decision>`, still the engineer's call.
  - **No scope at all**, or a feature built without a spec, so its row never got closing boxes (not a foundation) → infer the tail from the effective tier (feature tag, else project `**Workflow:**` default, else the risk of the change): stop after the build for a throwaway change, else `/check verify`, then `/test` and a fresh model `/check review` as the risk rises.
  - `/sync` at merge promotes new area conventions into `AGENTS.md`.

  Advise a fresh session (`/clear`, else a new chat) before the next feature: the files hold the state.

`/develop` never runs `/check verify`, `/test`, `/sync` or `/architect` for you.
