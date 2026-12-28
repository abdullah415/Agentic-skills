# Architect: Agent Skill and MCP discovery, asked for before it runs

Read this when the conversation settles **new** tools (framework, database, auth library, provider) or the engineer requests an extension update during design.

**Check local coverage before treating a record as answered.** Nothing left → skip discovery. Explicit extension updates still follow the shared installation rules.

- **An answer counts only where it governs**: `AGENTS.md` at the root or in a touched area, or the `Agent extensions:` line of a spec that governs this product and workspace: one its scope links, or one that is `Accepted`, `In Progress` or `Assumed`. Never one that is `Superseded`, `Not adopted`, an unlinked `Proposed` draft, a child its umbrella does not list, or another product's.

<!-- INSTALL-TARGET:START (identical in /architect and /audit) -->
**Local check before discovery.** Use targets explicitly requested now, else the project's stated policy. Folders and past installs show history only. If intent is unclear or policies conflict, ask once when evaluating partial coverage or an actual pick: Claude Code, Codex, Both or other. Recommend Both for a dual client project, else the current client. Silence → postpone.
- Honor applicable declines. For updates limit work to the requested picks. Check each intended client's skill path and source separately. Unknown → unverified. All covered → skip discovery. Explicit update → use Step 1 Name for the requested source and check shared impact below. Missing from some or all targets with one applicable recorded source → name that skill, source and missing clients in Step 1. Recommend reinstalling from there first, without a new search. Include known gaps in Step 3 even if discovery fails. Ask before choosing between conflicting sources. Missing without a usable source or postponed without a known pick → unresolved, eligible for discovery with consent. Keep declines specific to the offer. A recorded source is unverified until checked. Ask before replacing a different origin.
- Check MCP tools in this session only. Keep another client's connection record. Mark yours unverified if unseen. Mention it if relevant, no repeat search or connection offer unless requested.
- **Before any install or update**, resolve physical destinations across clients, including parent symlinks and Windows junctions. A single `-a` can update both clients or split a shared install. If an unselected client would change or sharing would break, show paths and ask: postpone (recommended to preserve both), approve the precise shared change, or isolate if verified safe. Never unlink automatically. Unclear impact, silence or unsafe separation → postpone.
- Require consent below and approval of each pick and affected targets. From repo root: `npx skills add <owner>/<repo> -p --skill <skill> -a <agent> -y` (repeat `-a` per approved target). Recheck paths, links and versions for all clients and report actual coverage. No installer → give the command and postpone.
<!-- INSTALL-TARGET:END -->

## Step 1: Ask first (the consent gate)

<!-- TOOL-CONSENT:START (identical in /architect, /audit and /sync; edit all or none) -->
**Asking is mandatory. Searching is not.** Nothing is searched, fetched, installed, or spawned for Agent Skill and MCP discovery until the engineer has picked. Offer four choices: find them for me, I will name the ones I want, no and record the decline, or not now. Only the first may run a search command. Never silently skip the offer, and never run a search before the engineer agrees to one.
<!-- TOOL-CONSENT:END -->

Recommend Name for known gaps alone, otherwise Find. Only search for unresolved tools. Include known gaps in Step 3 even if no search is needed. Say why in a sentence or two, in your own words: an Agent Skill teaches the agent a tool's real conventions, so the build follows them instead of guessing; an MCP server gives it live access to the real system rather than assumptions. Then ask:

- **question**: "Want me to find Agent Skills and MCP servers for this stack?"
- **header**: "Agent skills"
- **options**:
  1. `Yes, find them for me`: "I'll search the registry for the tools we just chose, then show you what I find. Nothing installs without your pick."
  2. `I'll name the ones I want`: "Tell me which skills or servers, and I'll add exactly those. No searching."
  3. `No, skip it`: "Build without them. I'll record the decline so nothing offers them again."
  4. `Not now, later`: "I'll note them in the spec's `## Follow-up` so you can add them when you want."

`Yes` → Steps 2 to 5. `I'll name the ones I want` → no search: confirm each with `npx skills add <owner>/<repo> --list` where practical, then Steps 4 and 5. `No, skip it` → only record the decline (Step 5). `Not now, later` → only record it as postponed (Step 5). No answer possible → treat as postponed.

## Step 2: Discover (only after `Yes, find them for me`)

The registry CLI needs Node.js. No `npx` → use web search if you have it. Neither, or offline → say discovery was not possible, postpone unresolved searches and continue to Step 3. Never install Node.js for this, and never present a candidate you did not find.

- **Inventory first.** Build a `TOOL_DISCOVERY_SET` from unresolved tools only, excluding known gaps: runtime, framework, router, styling or UI kit, database, ORM, auth, payments, email, storage, search, queue, AI or vector DB, testing, observability, hosting. Include public package names and aliases (npm, NuGet such as `Microsoft.EntityFrameworkCore`, PyPI, Go modules). Public names only: never a private package, feed URL, company or project name, or config value.
- **Run it in the background, keep interviewing.** Hand the set to one read only discovery subagent on a fast, low cost tier (the web helper in `SKILL.md` *Portability*, with its fallbacks). It returns ONLY the compact candidate list, grouped by technology. Collect it before the offer.
- **Detect fresh, never hardcode.** For each unresolved tool run `npx skills find <tool-or-package>`; if weak, retry aliases. Collect every credible skill; one hit must not end another tool's search. Confirm with `npx skills add <owner>/<repo> --list` when practical. MCP: your connector list first, else search `"<tool>" "MCP server"`. Max 5 web searches and 8 fetched pages in total, official registry and docs first.
- **Cache.** Reuse or write `docs/.agent-cache/tool-discovery/<slug>.md` (fresh for 30 days), excluding fully covered and declined items, retaining partial offers.

## Step 3: Offer what you found, the engineer chooses

One Agent Skills panel allowing several picks: "Install relevant Agent Skills for this stack?", every found skill grouped by technology, plus skip and decline. Then a separate "Optional MCP servers that could help this stack", same shape. Found nothing? Say so and move on.

## Step 4: Act on the pick

Apply the install rule above. The engineer connects MCP servers per client (see *Portability*).

## Step 5: Record

`AGENTS.md` may not exist yet, and `/audit` and `/sync` own it, so the spec carries the answer. Add one line to `## Follow-up`, only the parts that apply:

```markdown
- [ ] Agent extensions: installed `<skill>` (`<owner>/<repo>`, `<skills-dir>/<skill>/`, <agents>) · declined <tool> · postponed <tool> · MCP recommended, not connected: <server> · MCP connected: <server> (<agent>) · MCP unverified: <server> (<agent>)
```

`installed` only when the skill is on disk, with each agent it was installed for (and its folder, when they differ). `connected` only when its tools are available to you, naming only your agent. Never a key, token or connection value. `declined` means don't offer again; a skipped panel or `Not now, later` is `postponed`. Installed skills that shaped the design also go in **Implementation skills**.
