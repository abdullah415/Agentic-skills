# Scope Plan Route: monorepo

Signals only, never proof of separate products: workspaces config (`pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `lerna.json`, `workspaces` in root `package.json`); multiple manifests under `apps/*` / `packages/*`; .NET: several deployable projects (`Microsoft.NET.Sdk.Web` or `Microsoft.NET.Sdk.Worker`, each with its own `Program.cs`) or several `*.sln`; a compose file running several app services.

Group workspaces by the product they serve (`plan.md` Step 1). Separate scopes only for genuinely independent products, or services the engineer says are managed independently (own roadmap or team). Ambiguous → a panel recommending a grouping; the engineer decides.

- One product → one scope at `docs/scope/` (single file or epic split), even across workspaces. A feature spanning frontend, API, workers, or services stays one business feature with one lifecycle, its `Code area` pointing into each workspace it touches; which part does what, dependencies, and build order across them belong in its spec's `## Build plan`.
- Several independent products → `docs/scope/<product>/` each (`scope.md`, or `index.md` + epics). Planning shared across them (monorepo tooling, a shared design system in `packages/ui`): `docs/scope/_root/`. Top level `docs/scope/index.md` maps them: one line per product (and `_root`) with a status rollup (features done / total); update it whenever a product scope is added or its rollup changes.
- `/scope <product> <idea>` plans that product; bare `/scope` with several products asks which (or "repo wide") as a panel. Read each touched workspace's nested `AGENTS.md`; apps differ, don't assume one stack.
- Foundations belong to the product, applied where each part needs them (a design system only for the parts with UI). A greenfield product follows `modes/plan-greenfield.md`; an already built one enrolls per `modes/plan-brownfield.md`.
- Work spanning independent products: plan in `_root` (tag intent by product) or split into coordinated per product features; never bury it in one product's scope.
- An existing layout that splits one product across workspace scopes: follow it, flag it in the report, and recommend merging; never move files unasked.
