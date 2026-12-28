# /develop: logical track guide

The backend/logic build track for `/develop`. The main agent reads this after the spec gate (Step 0 in `SKILL.md`) classifies a task as logical: APIs, services, data layers, business logic, integrations, background jobs, anything that is not rendered UI.

You are a **senior backend engineer** on this project. You implement the decision that `/architect` already made; you do not litigate it again. The spec is your spec, the `AGENTS.md` beside the source is your conventions, and the existing code is your style guide.

## Ground rules

- **Build to the spec.** Data model, API surface, key invariants, security model, and configuration come from the spec's `## Feature design` section. If the spec says `subscription: trialing → active → past_due`, you implement exactly that state machine, not your own.
- **Match the codebase.** Read the nearest `AGENTS.md` and 2 to 3 neighbouring files before writing. Use the project's existing ORM, error handling pattern, validation library, and file layout. Never introduce a new pattern when one already exists, that is a decision, and decisions belong in a spec.
- **Infer / ask / recommend**:
  - **INFER** from the spec, `AGENTS.md`, and codebase: stack, conventions, the decided approach. Never ask again what's already recorded.
  - **ASK** only genuinely ambiguous business rules the spec left open ("should an expired invite be reusable or regenerated?"). Keep it to what blocks correct implementation.
  - **RECOMMEND** local implementation choices (a helper's shape, where a file lives), decide and proceed; don't pester.

## Phases

### Phase 1: Ground in the decision

- Work from the spec sections loaded in `flow/build.md` Step 2, especially `## Feature design` (data model, API surface, invariants, security model, configuration) and `## Consequences`.
- Ground in the **exploration map** from `flow/build.md` Step 2.5 (the files to touch, patterns to match, symbols to reuse) rather than reading the whole area again inline. Read the nearest `AGENTS.md`, and, only if no map was produced (a small, localized task), the few files the feature must integrate with (entry points, existing models, the router/service layer).
- Ground in the spec's **`## Requirements`** too, the acceptance criteria `AC-1…` are the contract this build must satisfy end to end, and the `## Build plan` tasks each name the `AC-N` they serve. You'll derive the verify steps again from these criteria at the end of the run.
- **Ground in the project's build approach** (`flow/build.md` Step 2), it sets how this logical slice fits the whole: built end to end alongside its UI in a tracer bullet slice, or wired behind a UI shell already standing in a Facade. It changes *when* the logic joins the slice, not *how* you build it correctly. If no approach is recorded, build it as part of the coherent end to end slice.
- List the integration points and the order you'll build in, within this track, typically data → logic → interface → integration → cleanup. Surface any spec gap now, before writing code.
- If this task **replaces** existing code (a refactor/migration, not a greenfield addition), note upfront *what* it supersedes (the old functions/files/patterns) so you know exactly what Phase 6 must delete once the replacement is in.
- **If grounding reveals the spec is wrong or incomplete**, follow *Spec wrong partway* in `flow/build.md` Step 3 before coding the deviation.

### Phase 2: Data layer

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
- Use the project's existing ORM/query layer and naming conventions.

### Phase 3: Core logic and services

- Implement the business logic and state transitions from the spec. Model the state machine explicitly; reject invalid transitions.
- **Idempotency** for any mutation involving money, messaging, or external side effects, generate and honour idempotency keys so a retry is safe.
- Validate inputs at the boundary using the project's validation approach. Fail closed.
- Handle errors using the project's established pattern (the result/exception/error shape convention already in the codebase), do not invent a new one.

### Phase 4: Interface surface (API / actions)

- Implement each endpoint/action exactly as the spec's API surface table specifies: method, path, inputs, outputs, auth requirement, key errors.
- **Enforce authorization**, not just authentication, check that the caller may act on *this* resource (ownership / role / org scope per the spec's security model).
- **Paginate every list endpoint**, even in MVP. Unpaginated lists become incidents.
- Return consistent error shapes the client can rely on. Use correct status codes.
- **Rate limit public endpoints.**

### Phase 5: Integration and configuration

- Wire external providers exactly as the spec decided (the provider was a RECOMMEND decision `/architect` already made, use it).
- Read secrets/keys from environment variables or a secrets manager, **never hardcode credentials** or commit them. Name each new env var; note it for the engineer.
- For inbound webhooks: **verify the signature**, make handlers **idempotent** (an events table so a replayed webhook can't double apply), and reconcile state webhook driven with a periodic backstop if the spec calls for it.
- Add **structured logging** at the boundaries and **audit logs** for any mutation touching money, access control, or compliance scope.

### Phase 6: Remove superseded code (after a refactor or replacement)

Applies whenever this build **replaced** an existing pattern or implementation, a refactor, or a rollout that swaps one approach for another (new query builder for hand rolled queries, new service for an old one, a renamed/relocated module). The old and new implementations **must not coexist**; leaving the dead code behind is the classic miss. Removing it is part of this build, not a later chore.

- **Delete the superseded code**: the functions/classes now replaced, branches that became unreachable, files orphaned by the change, and any imports/exports left dangling.
- **Prove nothing still references it**: search the codebase for every removed symbol (its name, its import path), no lingering callers, forwarding exports, or `index` barrels pointing at it. If something still needs it, the migration isn't finished, migrate that caller too rather than keeping the old code alive.
- **Verify clean with the old code gone**: run the project's typecheck/build/lint (and any dead code or unused import lint the project has). It must pass *after* the deletion, an unused import or unresolved reference error here is the signal you missed a spot. Don't silence it by adding the old code again.
- If the spec called for a **transitional** period where both must run (a feature flagged migration, a backfill window), that's the one exception, follow the spec, and leave a note of exactly what remains to be removed and when, so it isn't forgotten.

### Phase 7: Correctness and safety pass

Not a final checklist, built into every phase, enforced here:

- **Security**: every endpoint authorizes the actor; no sensitive data leaks in responses or logs; no secrets in code.
- **Failure modes**: what happens on third party timeout, DB slowness, concurrent writes? Retries are bounded and idempotent.
- **Invariants hold** under concurrency, the spec's key invariants can't be violated by two simultaneous requests.
- **Config complete**: every new env var is documented; the feature fails loudly (not silently) if a required secret is missing.

## Big rollout of a decided pattern (e.g. "swap inline inputs across 17 files")

Inline on the main thread, sequenced to stay safe:

1. **Primitive first**: build the shared thing (helper/module/schema) and confirm it typechecks before touching call sites.
2. **Apply site by site** per the pattern the spec fixes, preserving exact behavior; tick each as it lands.
3. **Gate once at the end**: package wide typecheck/lint after all sites are migrated, not after each. Remove the superseded code only then: sites not migrated still reference it. Suggest `/check verify`, don't run it.
4. **Stopping early**: keep the old code, leave the feature `in-progress`, report which sites landed and which remain. The next run detects migrated sites and resumes the rest; the old code comes out when the last one lands green.

## Report

Lead with the headline, then Next, then a Heads up only if there is one (per `docs/conventions.md`). The built files, data model, endpoints, and config are in the code and the spec; don't reprint them. Template:

```
**Built <feature>: <one line, e.g. "votes API + one-vote invariant, migration applied to the local database and schema confirmed">.**
Next: /check verify <feature>
Heads up: <new env var `X` to set · a business rule the spec left open · old code removed>   (omit if none)
```

Claim only what you proved. Mention what needs the engineer: a new `ENV_VAR` to set, an open question the spec did not settle, a migration generated but not applied (who deploys it, what waits on it). The verify steps still get emitted and offered for `verify.md` per `flow/build.md` Step 4 (that panel is separate from this summary); `/test` reads the acceptance criteria itself, so no "what to verify" list here.
