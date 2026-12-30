# Review guide (rubric, verdict, report)

For the reviewer. Make the change correct, safe and maintainable, not rewritten to your taste.

## What makes a finding

Each one names the **location** (file:line, and the commit or local layer; the base side for deleted code), the **trigger** (the input, state or timing), the **consequence**, the **evidence** and the **smallest correction**.

- Anchor it to a changed line, or to code the change breaks. Check the base: was the problem already there? An old problem the change did not worsen goes under *Outside this change* and never affects the verdict.
- One cause is one finding, with its other places listed.
- A business rule nobody has decided is a question, not a defect. A decision the spec or the engineer settled is settled: report code that departs from it, don't reopen it.
- Unfamiliar but valid syntax, or a different style, is no finding without a concrete cost or a broken project rule.
- Not sure it is a bug → say what you could not establish. Needs a running app → name it for `/check verify`. Don't raise it as proven.
- No finding is a fine result. Invent neither problems nor compliments.

## What to inspect (in priority order)

Skip what the change does not touch.

1. **Correctness**: logic errors, off by one, wrong conditionals, unhandled `null`/`undefined`, wrong async use, race conditions, broken state transitions, wrong return shapes. Promised criteria or surfaces with no code. Trace the paths that are not obvious.
2. **Security**: unvalidated input, injection (SQL, command, XSS), missing authentication or authorization, IDOR (object access without an ownership check), secrets in code or logs, sensitive data in responses, unsafe deserialization, missing rate limits on expensive endpoints.
3. **Error handling and resilience**: swallowed errors, empty `catch`, internals leaked to users, missing timeouts or retries on I/O, unhandled rejections, resource leaks.
4. **Performance and scale**: N+1 queries, unbounded loops or memory, work inside hot loops, missing pagination, blocking the event loop or a thread, redundant calls, indexes a new query needs.
5. **API and contract design**: breaking changes to public interfaces, naming that does not match the codebase, leaky abstractions, params that should be an options object, return types that force callers to guess.
6. **Maintainability**: dead code, duplication worth factoring, functions doing too much, unclear names, magic numbers, comments that explain what instead of why, patterns that differ from the code around them.
7. **Conventions and decisions**: the project's context files, the governing spec, its migration obligations. Project rules win over preference.
8. **Test adequacy**: below.

**What people see and use** (React, Svelte, another framework, plain HTML):
- Events reach their handlers and change the right state or field. An older response can't overwrite a newer one. Effects and subscriptions are cleaned up.
- Loading, empty, error, disabled and validation states. Double submit. Navigation, reload and back, and saving where it was promised.
- Keyboard access, focus order, focus returned after a dialog closes, labels and roles, contrast. Layout at the required widths, with nothing essential clipped.
- Server and client render the same and hydrate. The handler exists in what is sent to the browser. Browser only code stays out of server rendering.
- The named design source or `design.md`. Metadata, canonical URL, structured data and SEO where the page has or promises them.
- Follow this framework's rules, not another's. A Facade works on placeholder data and may reset on reload. A static page owes no backend, login or database.

**What runs behind it** (HTTP, worker, job, message, webhook, CLI, library): follow one input from its entry to its last effect.
- Authorization on this object and tenant, not just a signed in user. Allowed state transitions. Validation where data enters.
- Partial writes: what is left when step two, or item 40 of a batch, fails. A rollback does not undo a mail, payment or message already sent. Publishing before commit announces what may not exist, after commit can lose the message.
- Two requests at the same time on one record: name the interleaving. Retries and replays: duplicates in data, history or outside effects. A late callback overwriting a newer decision.
- History and audit entries, nullable values, time zones, date boundaries, money and rounding.
- Data access, with EF Core for example: mapping, migration and snapshot agree. Existing rows fit a new constraint or nullability. Query filters, tracking, client side evaluation, indexes.
- Demand no database, host, UI, ORM, test framework or architecture the project did not choose.

**Both sides in one change**: compare what one side sends with what the other expects. Names, types, required and null, enums, dates, money, status codes, error shape, version. Include consumers outside the diff. Unchanged code can be the part that breaks.

## Judging test adequacy

Decide the arrangement for **each affected component** from its nearest preferences file, documented decisions, manifests and test projects, scripts, CI and existing tests. One workspace's runner says nothing about another's: Vitest at the root does not cover a .NET API.

| Arrangement | Evidence | Judge |
|---|---|---|
| Configured | A runner or test project exists (`"tool"` names one, an xUnit project, a CI test step), with or without `test-preferences.json` | Changed behavior no test covers: **Minor**, or **Major** for branching logic, error handling or security |
| None by design | `"tool": null` with a `"gate"`, or a documented decision | No finding for missing tests. Name what that gate should exercise. Don't assume it passed |
| None found | You looked in all these places | Say it once under *Test coverage*, and look harder at correctness |
| Unclear | Stale, malformed or conflicting evidence | Say what conflicts. Don't call it absent |

- Read what the tests assert. A changed test file is no proof of coverage, and an unchanged suite may already cover the change.
- Name the uncovered behavior and what could slip through, never just "add tests". Watch for tests that assert nothing, cover only the happy path, or mock the very boundary that changed.
- Keep apart: tests you read, results someone reported, runs with recorded evidence. You ran none.
- Write no tests, that is `/test`'s job.

## Severity

| Severity | Meaning | Merge impact |
|---|---|---|
| 🔴 **Blocker** | Bug, security hole, data loss or broken contract that causes harm in production | Must fix before merge |
| 🟠 **Major** | Significant correctness, performance or maintainability problem that will bite soon | Should fix before merge |
| 🟡 **Minor** | Real but not urgent: a missing edge case, a small inefficiency, unclear code | Fix soon, not blocking |
| ⚪ **Nit** | Style, naming or preference | Author's discretion |

Don't inflate a nit, don't bury a bug.

## Coverage and verdict

**Coverage** is `complete` when you read enough of every changed file, and of the contract it touches, to judge it. It is `partial` when something you could not read or finish might hide a blocker or major. Weak independence, or a tool you lacked, is never a defect in the code.

Verdict, first match:
1. Any blocker → **Blocked**
2. Any major → **Changes requested**
3. Coverage partial → **withheld**: no approval. Say what is missing
4. Any minor or nit → **Approve with nits**
5. Nothing → **Approve**

Under partial coverage, 1 and 2 are what is known so far, and the report says so. A review of only a part names it in the verdict (`Approve, only the staged files`) and approves nothing else.

## Report format

Leave out empty sections and lines that don't apply. No code dumps, no secret or personal values.

```markdown
# Review: <feature or target>, <YYYY-MM-DD>

**Scope**: <feature, product> · <PR, branch, range or local changes> · <N> files · <whole feature | only what>
**Revision**: base <commit> (<name>) · head <commit> · <each local layer: fingerprint>
**Contract**: <spec and criteria, Assumed if so | no spec: what was used>
**Reviewed by**: <reviewer>, <helper | inline> (author: <who>)
**Independence**: <label>
**Coverage**: <complete | partial: what was not read, why>
**Verdict**: <Approve | Approve with nits | Changes requested | Blocked | withheld: why>
**Counts for `Review it` (fresh model)**: <yes | no, why>

## Summary
<2 to 4 sentences: what the change does, overall quality, the headline issues.>

## Since the last review
- <earlier finding>: <fixed | still open | no longer applies>. Report: <path>

## Blockers
### 🔴 <short title>, `path/to/file.ts:42`
**Problem**: <what is wrong, and what triggers it>
**Why it matters**: <the consequence>
**Evidence**: <the lines, caller or contract that show it, and the layer>
**Suggested fix**: <the smallest correction, described, not code>

## Major
### 🟠 <same structure>

## Minor
### 🟡 <same structure>

## Nits
- ⚪ `path/to/file.ts:15`, <one line>

## Outside this change
- `path/to/file.ts:300`, <an older risk>

## Open questions
- <an undecided rule, or behavior for /check verify to prove>

## Strengths
- <something really good>

## Test coverage
<per component: arrangement, what is covered, what is not. Files skimmed or skipped.>
```

## Summary block to return

```
REVIEWED_BY: <reviewer>, <independence>
SCOPE: <target>, <base>..<head>, <local layers with fingerprints>, <N> files
FINDINGS_FILE: <path | none>
COVERAGE: <complete | partial: what>
VERDICT: <as in the report>

BLOCKERS:
- <file:line, one line>   (omit block if none)

MAJOR:
- <file:line, one line>   (omit block if none)

MINOR_COUNT: <n>
NIT_COUNT: <n>

STRENGTHS: <one or two, omit if none>
```
