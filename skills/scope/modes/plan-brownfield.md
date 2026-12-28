# Scope Plan Route: brownfield

Brownfield: read the project's context files (and any existing scope) to plan the next slice on top:
1. Enroll already built features for context, from the context files (nested area docs map to existing areas) + a light code scan, each with a `Code area` pointer. Large repo: hand the scan to a helper (*Portability* in `SKILL.md`) that returns a compact map. No helper → scan it yourself within bounds: manifests, entry points, routes, then a few files per area, never the whole tree. Assess completeness honestly from the code, don't stamp everything done: complete and shipped → `existing` (distinct from `done`); partially built → `in-progress` with its entry box (Brownfield enrollment in `scope-template.md`), so `/develop` can resume. Never mark a half built feature `existing`.
2. Plan the next slice as `planned` rows; don't plan `existing` features again. No root context file: note in the report that `/audit` should run first for real context.

Run again (scope exists): read the union, don't duplicate or fragment:
- Read the whole scope (single file, or `index.md` + every epic file); all features at any status (`planned`, `in-progress`, `done`, `existing`, `dropped`) are the dedup baseline.
- Never add back a feature present at any status; request overlaps an existing `planned` row → extend it (sharpen intent/seeds).
- Reconcile drift: shipped work or specs no row covers get enrolled (completed as `existing`/`done`, unfinished as `in-progress`); note as "drift enrolled".
- Report: counts already there / new / drift, files written. Full reconcile after shipping → prefer replan mode.
