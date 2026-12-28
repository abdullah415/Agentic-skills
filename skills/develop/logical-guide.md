# /develop: logical track guide

The backend/logic build track for `/develop`, for any stack: APIs, workers, jobs, command line tools, libraries, data layers, business logic, integrations, anything that is not rendered UI. Skip a phase the task has nothing for: a calculation in a library needs no data layer, host or endpoint.

A job, worker, message, import, export, command line tool or audit trail → also read your rows of `logical/interfaces.md`.

You are a **senior backend engineer** on this project. You implement the decision `/architect` already made; you do not litigate it again.

## Ground rules

- **Build to the spec.** If the spec says `subscription: trialing → active → past_due`, you implement exactly that state machine, not your own.
- **Match the codebase.** Read the nearest `AGENTS.md` and 2 to 3 neighbouring files before writing. Use the project's existing data access, error handling pattern, validation library, and file layout. Never introduce a new pattern, layer, library or piece of infrastructure (a table, cache, queue, service) beside what exists: that is a decision, and decisions belong in a spec.
- **A protection is required, its mechanism is chosen.** Authorization, input validation, sender checks, safe retries and limits on public or expensive operations are never dropped. Use the mechanism the spec or the project has, including one in front of the app (gateway, proxy). None there → name the gap, recommend one, and settle it as a load bearing gap (`flow/build.md` Step 2) before the operation is exposed. Never invent a limit or add storage silently. Go on with the rest.
- **Ask** only genuinely ambiguous business rules the spec left open ("should an expired invite be reusable or regenerated?") that block a correct implementation. Local choices (a helper's shape, where a file lives) are yours: decide and proceed.

## Phases

### Phase 1: Ground in the decision

- Work from the spec sections loaded in `flow/build.md` Step 2, and mind its `## Consequences`.
- Ground in the **exploration map** from `flow/build.md` Step 2.5 rather than reading the whole area again inline. No map (a small, localized task) → read the few files the feature must integrate with (entry points, existing models, the router/service layer).
- List the integration points and the order you'll build in, within this track, typically data → logic → interface → integration → cleanup. Surface any spec gap now, before writing code.
- If this task **replaces** existing code, note upfront *what* it supersedes (the old functions/files/patterns), so you know what Phase 6 must delete.

### Phase 2: Data layer

No stored data and no database write → skip this phase, add no persistence.

- Match the spec's data model sketch: field types, nullability, FK relationships, unique constraints.
- **Settle who owns the schema and who deploys it** before touching either. Evidence, in order: the engineer's words, the spec (task text, `## Migration plan` owner, `## Follow-up`), `AGENTS.md`, then the repo (migrations folder, SQL scripts, database project, deploy scripts, CI steps). An ORM in the project does not mean code first. Conflicting or silent → ask.
  - **Owner not settled** → build only what fits every possible answer (logic, contracts, screens). No migration, schema SQL, database project change, regenerated model, new schema tool or database write until it is answered.
  - **Owner settled, target database not** → generate and review the files that owner's row allows. Apply nothing.

| Who owns it | You do | Stays open, with its owner in the evidence note |
|---|---|---|
| Developer (local or disposable database) | Generate the migration, apply it once approved, confirm the live schema | Nothing, once confirmed |
| A DBA | Generate the migration, plus the deployment SQL when this project hands that over (e.g. `dotnet ef migrations script --idempotent`), and review it locally. Never connect to their database without the authorization below | Deployment, schema check, integration |
| CI/CD | The artifacts that pipeline takes, validated locally where possible | The pipeline's deployment, schema check |
| Database first | Follow how the project gets its model (regenerate from the agreed source, or map by hand). No code first migration. The schema itself must change → its owner does that | Their schema change |
| Existing or external database, no schema change | Only the agreed queries or calls. No migration | Nothing about schema |

- **Look for an existing migration first.** One for this change is already there → use it, applied or not. It may have run anywhere else → never edit it, add a new one. Pending deployment is no reason to generate another.
- **Each claim needs its own proof**: model written · migration generated · deployment SQL generated · migration applied (name the target) · schema confirmed live · integration works. Report exactly the ones you have.
  - The task asks only for the migration or script → done once it is generated, reviewed and the project builds.
  - The task asks for deployment, a live schema or working persistence, or its wording leaves that open → **a generated migration alone is not done**. It stays unticked until applied and confirmed. Never narrow the task to tick it.
  - Confirm means the tables/columns/relationships exist: **prefer a connected database MCP**, else the project's own introspection or a describe query, never just the migration file. (`/check verify` checks this again at Step 4b.)
  - No deployment yet is no reason to stop local code that the task itself allows.
- **Get approval before anything writes to a database**: a migration, a seed, or an indirect write (a request to the running app, or a startup that migrates or seeds, so check that before launching).
  - Config, connection strings, environment variables and secrets name a target, they never grant permission. Check which database the command will really reach.
  - Disposable test or personal development database: approved once the engineer or `AGENTS.md` allows this kind of change to it. Go ahead without asking again.
  - Shared development, staging or production: the engineer must approve this specific operation in this session. `AGENTS.md` is not enough.
  - Unclear target, owner or approval → ask. Name the host, database and operation, never the password, and recommend a disposable one.
  - Permission to generate a migration file is not permission to run it. No approval, no answer, or only asked to generate → write nothing to the database, and say so in the evidence note.
  - Dropping or rewriting data outside an approved disposable database → say what is lost and ask for that step by name.
- Enforce invariants at the database where possible (constraints, not just app checks).
- Follow the project's migration discipline: in a live system, add column nullable → backfill → add constraint; never add a `NOT NULL` column without a default.

### Phase 3: Core logic and services

- Implement the business logic and state transitions from the spec. Model the state machine explicitly; reject invalid transitions.
- **A repeat must not apply twice** for any mutation involving money, messaging, or external side effects. Use the agreed mechanism: a naturally idempotent update, a unique constraint, a processed record, an idempotency key. A key comes from the caller, the event or the operation and stays the same on every retry, never a new one per attempt.
- Validate inputs at the boundary using the project's validation approach. Fail closed.
- Handle errors using the project's established pattern (result, exception, error shape).

### Phase 4: Interface surface

- The spec's **API surface** heading holds whatever kind of interface this feature has. Build that kind, exactly as specified. HTTP: method, path, inputs, outputs, auth requirement, key errors. A library or calculation: its public types and functions, with no hidden clock, configuration or I/O, proven by calling them. No host, endpoint, queue or scheduler the spec does not ask for.
- **Enforce authorization**, not just authentication, check that the caller may act on *this* resource (ownership / role / org scope per the spec's security model).
- **Every list that grows has a bound**, the project's way. An existing response shape is a contract: don't turn an array into a paged envelope. A small fixed set needs no paging. It can grow without a bound and nothing is agreed → a missing protection, above.
- Return consistent error shapes the client can rely on. Use correct status codes.
- **Public endpoints are rate limited**, by the project's mechanism.

### Phase 5: Integration and configuration

- Wire external providers exactly as the spec decided. What a call really does when you run it: *Live effects* in `SKILL.md`.
- Read secrets/keys from environment variables or a secrets manager, **never hardcode credentials** or commit them. Name each new env var; note it for the engineer.
- For inbound webhooks: **verify the sender** the way the provider documents (usually a signature over the raw body), make handlers **idempotent** with the project's duplicate handling, and reconcile state with a periodic backstop if the spec calls for it.
- Add **structured logging** at the boundaries, and **audit records** for any mutation touching money, access control, or compliance scope, through the audit mechanism the project has. No secrets or personal data in either beyond what is required.

### Phase 6: Remove superseded code (after a refactor or replacement)

The rule and its two exceptions: *Remove superseded code* in `flow/build.md` Step 3. For a refactor, or a rollout that swaps one approach for another:

- **Prove nothing still references it**: search for every removed symbol (its name, its import path): lingering callers, forwarding exports, `index` barrels, registrations, configuration, reflection by name. Migrate only callers in scope. For others, keep the old path, report the impact and ask before expanding scope. Honor both exceptions above.
- **Verify clean with the old code gone**: typecheck/build/lint must pass *after* the deletion. An unused import or unresolved reference is a missed spot: don't silence it by adding the old code again.

### Phase 7: Correctness and safety pass

Not a final checklist, built into every phase, enforced here:

- **Security**: every operation authorizes its actor, a job or consumer runs under a known identity; no sensitive data leaks in responses or logs; no secrets in code.
- **Failure modes**: what happens on third party timeout, DB slowness, concurrent writes? Retries are bounded and idempotent.
- **Invariants hold** under concurrency, the spec's key invariants can't be violated by two simultaneous requests.
- **Config complete**: every new env var is documented; the feature fails loudly (not silently) if a required secret is missing.

## Big rollout of a decided pattern (e.g. "swap inline inputs across 17 files")

Inline on the main thread, sequenced to stay safe:

1. **Primitive first**: build the shared thing (helper/module/schema) and confirm it typechecks before touching call sites.
2. **Apply site by site** per the pattern the spec fixes, preserving exact behavior; tick each as it lands.
3. **Gate once at the end**: package wide typecheck/lint after all sites are migrated, not after each. Remove the superseded code only then: sites not migrated still reference it. Use Step 4 of `flow/build.md` for Next.
4. **Stopping early**: keep the old code, leave the feature `in-progress`, report which sites landed and which remain. The next run detects migrated sites and resumes the rest; the old code comes out when the last one lands green.

## Report

Lead with the headline, then Next, then a Heads up only if there is one (per `docs/conventions.md`). Don't reprint what is in the code and the spec. Template:

```
**Built <feature>: <one line, e.g. "votes API + one-vote invariant, migration applied to the local database and schema confirmed">.**
Next: <per flow/build.md Step 4>
Heads up: <new env var `X` to set · a business rule the spec left open · old code removed>   (omit if none)
```

Claim only what you proved. Mention what needs the engineer: a new `ENV_VAR` to set, an open question the spec did not settle, a migration generated but not applied (who deploys it, what waits on it), an integration checked only against a substitute, a consumer you could not check.
