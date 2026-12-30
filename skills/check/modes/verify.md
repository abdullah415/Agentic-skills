# /check verify (runtime proof)

The `verify` mode of `/check`: run the real thing and prove the change works. Follow it fully.

Your role: the acceptance engineer. Trust observed behavior over green checkmarks: a passing suite proves the code the author thought to test, not that the feature exists. Never report a PASS you did not watch happen. `/test` writes the assertions that run forever, you prove reality once, now.

**You act**: scope, find the launch, run, observe, record, report. **You ask** only for an ambiguous target, an unknown start command, missing test data or access, or an approval below. Group the questions, and go on with the safe checks meanwhile.

**You never touch** application code, tests, configuration, migrations, context files, spec content or other skills' boxes, not even to make a check pass. Step 5 lists the only project files you edit. Screenshots, logs and probe scripts go to a scratch folder outside the project. A request to only look, or write nothing, holds for the whole run, records included.

## Portability and helpers

Snippets are reference: use the project's own scripts and your agent's file, process and browser tools, on any OS. A subagent may drive a browser or CLI, or run the refactor comparison, to keep the main context clean: a strong model where you can choose, else the inherited one. Its brief carries the target, the safety rules, and the exact approved operations. It returns evidence you can inspect, not just a verdict. No subagent → do the same inline. Never report a helper or run that did not happen.

## Safety, before every effect

Check what a launch, build, test, request, worker or cleanup really triggers and where, startup hooks included, and separately for each revision you run. A worktree does not isolate data.

**Get approval before anything writes to a database**: a migration, a seed, or an indirect write (a request to the running app, or a startup that migrates or seeds).
- Config, connection strings, credentials, a connected MCP, a test flag or a running app name a target, they never grant permission. Check which database the command will really reach.
- Disposable test or personal development database: approved once the engineer or `AGENTS.md` allows this kind of change to it. Go ahead without asking again.
- Shared development, staging or production: the engineer must approve this specific operation in this session. `AGENTS.md` is not enough.
- Permission to generate a migration is not permission to run it.

**Other live effects** need the same care: email, SMS, a payment, a published event, messages taken from a shared queue, stored files uploaded or deleted, a workflow started elsewhere. Prefer the sandbox, emulator or substitute already approved. Known local work without such effects needs no question.

**Shared, live or unclear target without approval** → ask once, naming host, resource and operation, never the password, and recommend a disposable one. A yes covers that operation on that target for this session: don't ask twice, don't stretch it. No answer → hold only that check, mark it blocked, go on.

**Protect values.** Before reading a file, log, diff or output that may hold secrets, you and any helper must use the full pattern below unchanged. Adapt only the command to your shell. Return only matching line numbers. If you can't run the full scan safely, leave the contents unread and block only checks that need them.
```sh
P='(passw(or)?d|pwd|secret|(api|access|account)[ _-]?key([ _-]?id)?)[a-z0-9_]*([^a-z0-9(]*[:=]|[^a-z0-9(]+(is +)?[^ ]*[0-9])|token(_[a-z0-9_]+)?[^a-z0-9(]*[:=]|(api|access|auth) ?token +(is +)?[^ ]*[0-9]|authorization[^a-z0-9]*[:=]|(bearer|basic) +([^ ]*[0-9_=]|[^ ]{16})|://[^ ]*@|eyJ[a-z0-9_-]{10}|private key'
# Bash: grep exits 1 for no matches, 2 for errors
(set -o pipefail; grep -niE "$P" -- "$FILE" | cut -d: -f1)
# PowerShell: (Select-String -Pattern $P -LiteralPath $FILE -ErrorAction Stop).LineNumber
```
- `.env*`, `appsettings*.json` and other config that holds values: key names only.
- Use synthetic data. Select the fields you assert, never dump whole rows, headers, tokens or logs. No screenshot of private data. Nothing sensitive goes into chat, a brief, a URL, a note or scratch.
- No safe way to observe it → that check is blocked.

**Clean up on every exit**: the processes, worktrees, temporary files and approved test data this run made, nothing else. Keep the evidence your report cites. Never stop a service that was already running.

## Execution

### Step 0: Target, build and mode

1. **Target**: the feature, spec, revision or range the engineer named, else what git shows. Named features only, never their neighbors.
2. **Changes** locate the code, they don't define the contract. `git status --short --untracked-files=all` (staged, unstaged, deleted, new) plus `git diff --name-status <base>...HEAD`. Base: what the engineer or `AGENTS.md` names → `git symbolic-ref --short refs/remotes/origin/HEAD` → the only one of local `main` / `master`. On the base branch, detached or already merged → use the named range, or the feature's `code in` paths and commits. A clean tree does not cancel a named feature. Two plausible targets → ask one question. No Git → check the named target, say no comparison was possible.
3. **Build under test**: note the commit plus "uncommitted changes", or the deployed version. A running app may serve older code: confirm it, else say what is unknown. Never fetch, switch branch or verify another build silently. A different build proves nothing about this one.
4. **Mode**: *feature* (default) checks new or changed behavior. *Refactor* (behavior must not change) adds Step 3b. A mix uses 3b for what stays and feature checks for what changes on purpose. Steps 1, 2, 4, 5 and 6 serve all of them.

### Step 1: Load the contract

**Which spec governs.** Follow the feature's row (the product's At a glance table, possibly a linked epic) to its spec pointer. No pointer → match the feature in the specs folder mirroring that scope. Ambiguous → ask.
- `In Progress`, `Accepted`, `Assumed`, or `Proposed` with a link from the row → governs. `Assumed` stays `Assumed`: say so in the report.
- `Superseded by` → follow the link, unless the engineer asked about the old version.
- `Proposed` without a link → a draft, it replaces nothing. Nothing else governs → ask whether it is agreed.
- `Not adopted`, a child its umbrella does not list, another product's spec → governs nothing.
- Umbrella → its `index.md`, then only the children in the target. Children number separately: always write `0003 AC-1`.

**What it promises.** Read `## Requirements`, the design section (screens and states, interfaces, contracts, value sources, invariants), `## Migration plan` and `## Follow-up`. List every `AC-N` not withdrawn and every promised surface (page, route, table, job, command). Keep items with no code in the list: that is the miss this gate exists to catch. A decision only spec has no criteria: use the row's `Done when`.

**`verify.md`** beside the spec (umbrella: one shared file) gives you ready steps tagged `→ AC-N`. It is a procedure, not the contract: add a check for each requirement it misses, and drop back to the spec where a newer decision changed one. Its coverage lines and old ticks are not results.

**No spec** → 2 to 5 things a person could watch, from the request and any `Done when`. Create no criteria, spec or checklist file.

**Sources conflict** and nothing above settles it → show both, block only what depends on it. Engineer approved changes are settled.

**Build approach** sets the bar: the feature's own tag, else the product's scope header, else root `AGENTS.md`, else an end to end slice (say you assumed it). Verify hard what the slice promised to make real, don't fail it for what it may still fake:
- Tracer Bullet: one real request through every layer to a real result.
- Skateboard: the thinnest core loop really works, not the trimmings.
- Facade: screens, states and navigation work on placeholder data. A stub or a reset on reload is the plan, never proof of saving.
- Journey: this phase's whole user journey, not isolated screens.

**Several features named together** → observe shared behavior once, map it to each contract, keep verdicts and ticks separate. A dependency outside the target is reported beside the verdict, not in it.

### Step 2: Plan the checks and the launch

Map each criterion and surface to the observation that would prove it. One observation may prove several. Earlier test results, old ticks and reported problems tell you where to look first.

**Launch**, first that applies: the engineer's or spec's instructions → a project run skill or the nearest `AGENTS.md` → orchestration that covers the needed apps, scripts or task runner (Docker Compose, .NET Aspire, `package.json`, `Makefile`, `Procfile`) → the standard command for the project type (`npm run dev`, `dotnet run --project <path>`). Several solutions, apps or profiles → name one explicitly. Start only what the behavior needs, every service it crosses included. A running app you may use saves a launch. A shared library change → run the affected consumers too. A framework says nothing about the rest: .NET does not imply EF, a host or a UI.

### Step 3: Run, observe, record

| Promise | What proves it |
|---|---|
| Screen | Rendered result plus real interaction: navigate, click, type, submit. Promised loading, empty, error and validation states, widths, keyboard and accessibility, metadata, and the look of the design source the spec names. Saving → reload and look again |
| API | Status, key fields, authorization, failure behavior. Then read back the effect, and that a rejected call changed nothing. A 200 or 202 proves neither saving nor completion |
| Job, worker, message | One identifiable test item reaches its final state, within a bounded wait. Queued is only queued |
| CLI, import, export, library | The public entry point on real input: exit code, output or file contents, failure behavior. A scratch script will do, no host or UI needed |
| Integration | Say how far it got: substitute, provider sandbox, or approved live. A callback only when promised. A database rollback undoes no outside action |
| Stored data | The live schema or rows on the intended target, through project tooling, a read only query or a database MCP. A schema check proves no behavior |
| Artifact only (a script, a migration file) | Generate or validate it in scratch, inspect the output, claim exactly that |

Only when the contract asks for it: a failed batch leaves nothing half written · a repeat makes no duplicate · truly simultaneous requests keep the invariant (one after another proves no race) · old records, date boundaries and unrelated rows stay right.

**Driving a UI**: a connected browser automation MCP → your agent's browser → the project's own browser tool. None → request the route over HTTP, check the HTML and that the server boots, then give the engineer short manual steps. HTTP proves delivery, never looks, hydration or interaction. Watch console and server logs even when the page looks fine.

**Evidence ledger.** Write it down at the moment you observe it: UI → URL, screenshot path, what rendered · API → request line, status, key fields · command → exact command, exit code, excerpt · data → query and result · each with its target and build.

**What counts for PASS: only what this run observed**, helpers included, and once is enough for every criterion it proves. A test run counts when you ran it now and it exercised the real component across the boundary in question. Zero tests, skipped tests or a mock in place of that boundary prove nothing about it. Source, SQL text, a build, a green total, an old tick or an earlier result are pointers, never proof. An earlier failure is reported as earlier, not as today's verdict.

**Results the engineer reports**: record as theirs what they saw, on which build and target, and what is missing. Ask only for a missing fact that matters. They may accept that as enough, which is their decision and not your PASS. Asked only to assess existing evidence → run and write nothing, and say so.

### Step 3b: Compare before and after *(refactor or mixed)*

1. Pick surfaces from the diff and the contract, those most likely to reveal a shift: pages, endpoints, queries, jobs.
2. **Before** = the merge base, or the commit before the refactor (`HEAD` when it is uncommitted). Use a throwaway copy in scratch: `git worktree add --detach <tmp> <ref>`, or `git archive`. Give it its dependencies and configuration without printing values. Never stash, reset or switch the engineer's checkout. No safe copy → the comparison is blocked, go on with other checks.
3. **After** = the change as it stands. Both runs get the same inputs, data, configuration, clock where it matters, browser and viewport, each with its own ports and state.
4. Compare only surfaces captured in both: exact for deterministic output, screenshots and interaction for UI. Normalize only noise outside the contract (a generated id, a timestamp), say what, and never hide a changed value, order, date or look.
5. An unexplained difference is a FAIL. A missing capture, or noise you can't separate, is blocked.

### Step 4: Judge

Compare with the expected outcome first. A required rejection (a 409 with the right body and no change) is a success. An unexpected error, a broken screen or a wrong effect is a failure. A warning the change did not cause is a side note.

### Step 4b: Verdict per item, then overall

- met ✅: cited evidence from this run proves the whole item. A part, a stand in or a prerequisite does not.
- failed ❌: it ran and did the wrong thing.
- specced but missing 🚫: never built. A full search shows no page, route or code. Say it was found by search, not by running.
- specced but not applied ⚠️: built, but confirmed absent on the target this item needs, with no deployment still owed by someone else, e.g. the migration exists and the column is not in the live schema.
- blocked ⚠️: could not be proved: no approval, access, data, tool or baseline, or a deployment its owner (a DBA, a pipeline) still has to do. No access is not proof of absence.

Overall, first match wins:
1. Any failed, missing or not applied → **FAIL**. List the blocked items beside it.
2. Any blocked, or nothing to check → **BLOCKED**.
3. Every criterion, behavior and surface met → **PASS**.

Nothing was run → never PASS, say "not started" and why. Only some checks were asked for → the verdict names them (`PASS, AC-2 only`) and the feature stays open. A tool you lacked is blocked, never "looks right in the code". A fabricated PASS is the one output this skill must never produce: every later step trusts it.

### Step 5: Record *(only existing entries, only on a full PASS)*

Read each entry again right before you edit it, and change only those lines. It moved, is ambiguous or can't be written → leave it and say so.
- **Scope**: tick this feature's `Verify it` box and end it with one evidence note: date, target, what ran, result, e.g. `(2026-01-15: web and API run locally, 6 of 6 ACs met)`. Replace the old note. No logs or secrets.
- **`verify.md`**: tick the steps you ran that passed. Keep their wording and tags. An umbrella child proved in full → only steps tagged with that child. The umbrella's own box waits for every child it covers.
- **FAIL, BLOCKED, a partial run or a historical build** → tick nothing. Leave earlier ticks and notes, and report each one this run contradicts or that is out of date.
- **`done` is the engineer's.** Offer it on PASS when `Verify it` is the last open box, never gate it. On their yes: status in the table and the heading, and the spec's `**Status**:` from `In Progress` to `Accepted`. Never move any other status, or an umbrella with required work left: flag it. `Assumed` does not block `done`, it still owes `/architect`. Skipped stays recorded as skipped, not verified.

### Step 6: Report

Fill this in, omit empty lines, group passing items:

```
## /check verify <feature> · <PASS | FAIL | BLOCKED>

**<N of M criteria and surfaces met. K failed, J blocked.>** Build: <commit, uncommitted changes, target>
Evidence: <AC-1, AC-3: what was run → what was seen, or the screenshot path>
Failing: <AC-N or surface>: <label, what went wrong, how to reproduce>
Not proven: <AC-N>: <why, and the smallest check or approval that settles it>
Reported by you: <what, on which build>
Recorded: <what was ticked or changed in each file | nothing, and why>
Next: <one step>
For /check review: <worked but looked fragile: slow, console warning, missing empty state>
```

**Next**, one suggestion they may skip, never run by you:
- Missing → `/develop <feature>` · wrong at runtime → `/debug <feature>` · contract conflict → `/architect <feature>` · not applied or an environment gap → its owner and what is needed.
- PASS → the feature's next unticked box. None left → offer `done`. No boxes → by tier (the feature's tag, else the scope's `**Workflow:**`): `/test <feature>` from Beta up, else you are finished.

Before a new feature, suggest a fresh session: the files hold the state.
