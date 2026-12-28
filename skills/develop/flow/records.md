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

**Write it.** Use only the sections that have steps: backend work gets no `UI / manual` section, unless a person has to do something by hand. Existing file → keep every step and tick, add only steps that are not there in other words, and refresh the coverage lines and date. New steps start unticked, even when you ran something similar: ticks belong to `/check verify`.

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

1. **Look, change nothing yet.** Does `NNNN-title/` exist? Which files link to the old path (search scope files, specs, `AGENTS.md`, `CLAUDE.md`, docs and code comments for `NNNN-title`)? Which relative links inside the spec break one folder deeper? List each one as file, exact old text → exact new text, `#anchor` kept. This is your undo list: keep it in the session, write no backup files.
2. Folder already there, two specs with that number, or a link you cannot resolve → stop, keep the steps in the report and say why.
3. Ask, naming the move and every file whose link changes: `Move it and save` (recommended) · `Just show the steps`. No answer → don't move, show the steps.
4. Read the spec and those files again. Changed since step 1 → start over from there.
5. Move it, fix the relative links inside it, repoint only the links you listed, write `verify.md`.
6. **Check**: every link on the list opens, inside the spec and pointing to it, anchors too. Nothing names the old path any more. `verify.md` is in the new folder.
7. **Something failed** → finish it only when the fix is clear and inside what was approved. Otherwise undo the whole move. Putting the spec file back alone breaks the links again.
   - First see whether all of it can be undone: each new text on your list is still there, `verify.md` is as you wrote it, the old path is free. Someone changed one of these → change nothing more, and report what is inconsistent now and what they need to decide. Their other edits in the same files are no obstacle, they stay.
   - Then go backwards through what you really did: delete the `verify.md` you made, put every old link text back, in the other files and in the spec, move the spec to its old path, and remove the folder if you made it and it is empty.
   - Check as in step 6, now for the old paths, before you say it is undone. Ticks and evidence notes from before the move stay. Show the steps in the report.

Never create a spec just to hold verify steps.
