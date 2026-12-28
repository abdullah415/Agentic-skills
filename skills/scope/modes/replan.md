# Scope Mode: replan

## Replan (the living rhythm, run after a feature or phase ships)

1. Read the entire Step 0 scope (single file or `index.md` + epics). Open with branch and remote ahead/behind, counts by status and the resume point for each `in-progress` feature. Follow code pointers to check changes since last run against linked specs across all affected workspaces.
2. Tick only confirmed work. Keep valid status changes by `/develop`, `/check`, `/test` and `/sync`. Code alone proves neither verification nor test success; the box's evidence note does. For missing or stale execution evidence (code changed since, per git history), keep prior ticks, leave unproven steps open and list what is unverified. Never rerun migrations or other state changes to find out. Implementation complete but `done` unconfirmed → report remaining steps and ask the engineer. Retain `assumed decision (spec NNNN)` until ratified.
2a. Label the decision debt `SKILL.md` asks you to report:
   - Governing spec is `Assumed` → "awaiting ratification (spec NNNN)".
   - `in-progress` or `done` with `needs a decision` and no governing spec → "implementation started without a required spec".
   - Spec and scope disagree → flag for reconciliation, never report the spec as missing.
3. Enroll needs surfaced during the build: read shipped features' spec `## Consequences` and `## Follow-up` sections; a follow-up (e.g. "add rate limiting") not yet a scope row becomes a new `planned` row with intent, tier and `Needs spec?` per the shared invent test; the scope grows from real build feedback.
4. Reprioritize / reorder: sequence `Order` again, adjust `Phasing` for work not yet built; foundations stay first; work dropped from scope → `dropped`. Only if risk changes materially (e.g. payments or auth), ask with a decision panel. Show all four tiers with checks and suggested completion points (Legend in `scope-template.md`). Recommend one with a reason. Change `**Workflow:**` only on confirmation. Preserve explicit overrides.
4a. Ask before tagging a row that has an entry command `needs a decision` or routing it to `/architect`. Without a yes, leave the row and report it. Restore entry commands missing from unfinished rows only.
5. List `in-progress` work. Recommend resuming it by default. Flag blocked dependencies. Queue the lowest `Order` `planned` rows with prerequisites met. Identify independent work safe to run in parallel. Show each feature's first unchecked box as its next action (e.g. `/audit`, `/architect`, `/develop`, `/check verify`, `/test`). An `in-progress` feature with no boxes (older scopes) → first add its entry box per Brownfield enrollment in `scope-template.md`.
6. Report via the completion block (mode: replan): marked done, enrolled from spec follow-up items, reordered/dropped, next step.
