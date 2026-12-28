# Develop: writes into the specs folder

Read this only to record an `Assumed` spec or an added assumption, or to save verify steps. These are the only writes `/develop` makes beside a spec's status line and task ticks (*Artifact ownership* in `SKILL.md`).

## Record an assumption

Only after the engineer picked `Build now, record it as an assumed spec`, and before any code. Never on your own initiative, and never for a fact another system controls (a provider's header, field or limit): assuming it does not make it true, so verify it or leave that work out.

Resolve the specs folder the way `/architect` does: `docs/scope/` → `docs/specs/`, `docs/scope/<x>/` → `docs/specs/<x>/`. Take the next free `NNNN` (list again right before writing, never overwrite) and write `NNNN-<slug>.md`:

```markdown
# NNNN · <feature>

**Status**: Assumed
**Date**: <today>
**Authorized by**: <engineer>, during /develop

## Owed decision
<the specific load bearing choice that was not made>

## Assumption built on
<the concrete assumption this build will use>

## Code area
<the paths this build will touch>

## Requirements
<acceptance criteria seeds carried from the scope Done when, if any>

## Ratify
This decision was recorded by /develop, not deliberated. Run `/architect <feature>`
to deliberate and ratify it. Until then it stays flagged as an owed decision; it does not block marking the feature `done`.
```

Point the feature's scope `spec` link at it and add the note `assumed decision (spec NNNN)`. The feature is `in-progress`, the spec stays `Assumed` through the whole build and after `done`. Only `/architect` clears it.

**Another assumption, same feature.** The spec is already `Assumed` and the engineer just answered or authorized one more point → append it to `## Assumption built on`, dated, with who authorized it, and extend `## Code area` if needed. Change nothing already written there. The new point contradicts a recorded one, or the spec has any other status → `/architect <feature>: <the point>`.

## Save verify steps

Only after the engineer picked `Save to verify.md`. The file sits beside the governing build spec, where `/check verify` and `/test` look for it:

| Governing spec | `verify.md` goes |
|---|---|
| `NNNN-title/index.md` | In that folder |
| An umbrella, or one of its children | The umbrella's folder, one file for all. Tag each step with its child, `→ 0003 AC-N`, because children number their criteria separately. Never promote a child or change the manifest |
| A single file `NNNN-title.md` | Needs promotion first, below |

**Write it.** Existing file → keep every step and tick, add only steps that are not there in other words, and refresh the coverage lines and date. New steps start unticked, even when you ran something similar: ticks belong to `/check verify`.

```markdown
# Verify: <feature> · spec NNNN · updated <date>
_Steps derived from spec NNNN acceptance criteria. `/check verify` runs these; `/test` locks the durable ones._
## UI / manual
- [ ] <action> → <expected>        → AC-N
## Commands
- [ ] `<command>` → <expected>     → AC-N
## Acceptance-criteria coverage
- AC-1 … covered by step … · AC-2 … · AC-3 not covered yet, waits on …
```

**Promote a single file spec** (`NNNN-title.md` → `NNNN-title/index.md`). The file moves whole: same content, status and history. Do not split out a `rationale.md`; `/architect` does that if it wants to.

1. Look, change nothing yet: does `NNNN-title/` exist? Which files link to the old path (search scope files, specs, `AGENTS.md`, `CLAUDE.md`, docs and code comments for the filename)? Which relative links inside the spec break one folder deeper?
2. Folder already there, two specs with that number, or a link you cannot resolve → stop, keep the steps in the report and say why.
3. Ask, naming the move and every file whose link changes: `Move it and save` (recommended) · `Just show the steps`. No answer → don't move, show the steps.
4. Read the spec and those files again. Changed since step 1 → start over from there.
5. Move it, fix the relative links inside it, repoint only the link targets you listed, write `verify.md`.
6. Search for the old path again and open each changed link. One is broken → fix it, or move the file back and say so.

Never create a spec just to hold verify steps.
