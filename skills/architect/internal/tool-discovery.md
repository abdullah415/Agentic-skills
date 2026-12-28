# Architect: Agent Skill and MCP discovery, asked for before it runs

Read this only when the conversation settles one or more **new** tools (a framework, database, auth library, provider, and so on).

**Leave out what is already answered.** Nothing left → skip this file.

- **An answer counts only where it governs**: `AGENTS.md` at the root or in a touched area, or the `Agent extensions:` line of a spec that governs this product and workspace: one its scope links, or one that is `Accepted`, `In Progress` or `Assumed`. Never one that is `Superseded`, `Not adopted`, an unlinked `Proposed` draft, a child its umbrella does not list, or another product's.
- **Declined** there → leave it out. **Postponed** → may be offered again.
- **Installed or connected** there is a record, not proof. Check the skill is on disk where each target agent reads it, and the server's tools are available to you. A skill missing for one target only → offer the same skill for it, no new search. Gone everywhere → treat it as unanswered. A server recorded for another agent → `unverified` for you, mention it only if the design needs it.

## Step 1: Ask first (the consent gate)

<!-- TOOL-CONSENT:START (identical in /architect, /audit and /sync; edit all or none) -->
**Asking is mandatory. Searching is not.** Nothing is searched, fetched, installed, or spawned for Agent Skill and MCP discovery until the engineer has picked. Offer four choices: find them for me, I will name the ones I want, no and record the decline, or not now. Only the first may run a search command. Never silently skip the offer, and never run a search before the engineer agrees to one.
<!-- TOOL-CONSENT:END -->

Say why in a sentence or two, in your own words: an Agent Skill teaches the agent a tool's real conventions, so the build follows them instead of guessing; an MCP server gives it live access to the real system rather than assumptions. Then ask:

- **question**: "Want me to find Agent Skills and MCP servers for this stack?"
- **header**: "Agent skills"
- **options**:
  1. `Yes, find them for me` (recommended): "I'll search the registry for the tools we just chose, then show you what I find. Nothing installs without your pick."
  2. `I'll name the ones I want`: "Tell me which skills or servers, and I'll add exactly those. No searching."
  3. `No, skip it`: "Build without them. I'll record the decline so nothing offers them again."
  4. `Not now, later`: "I'll note them in the spec's `## Follow-up` so you can add them when you want."

`Yes` → Steps 2 to 5. `I'll name the ones I want` → no search: confirm each with `npx skills add <owner>/<repo> --list` where practical, then Steps 4 and 5. `No, skip it` → only record the decline (Step 5). `Not now, later` → only record it as postponed (Step 5). No answer possible → treat as postponed.

## Step 2: Discover (only after `Yes, find them for me`)

The registry CLI needs Node.js. No `npx` → use web search if you have it. Neither, or offline → say discovery was not possible, record the tools as postponed, and carry on with the spec. Never install Node.js for this, and never present a candidate you did not find.

- **Inventory first.** Build a `TOOL_DISCOVERY_SET` from every new tool this feature touches: runtime, framework, router, styling or UI kit, database, ORM, auth, payments, email, storage, search, queue, AI or vector DB, testing, observability, hosting. Include public package names and aliases (npm, NuGet such as `Microsoft.EntityFrameworkCore`, PyPI, Go modules). Public names only: never a private package, feed URL, company or project name, or config value.
- **Run it in the background, keep interviewing.** Hand the set to one read only discovery subagent on a fast, low cost tier (the web helper in `SKILL.md` *Portability*, with its fallbacks). It returns ONLY the compact candidate list, grouped by technology. Collect it before the offer.
- **Detect fresh, never hardcode.** For EACH tool run `npx skills find <tool-or-package>`; if weak, retry aliases. Collect every credible skill; one hit must not end another tool's search. Confirm with `npx skills add <owner>/<repo> --list` when practical. MCP: your connector list first, else search `"<tool>" "MCP server"`. Max 5 web searches and 8 fetched pages in total, official registry and docs first.
- **Cache.** Reuse or write `docs/.agent-cache/tool-discovery/<slug>.md` (fresh for 30 days), subtracting installed and declined before offering.

## Step 3: Offer what you found, the engineer chooses

One Agent Skills panel allowing several picks: "Install relevant Agent Skills for this stack?", every found skill grouped by technology, plus skip and decline. Then a separate "Optional MCP servers that could help this stack", same shape. Found nothing? Say so and move on.

## Step 4: Act on the pick

<!-- INSTALL-TARGET:START (identical in /architect and /audit; edit both or neither) -->
**Which agents get it.** Settle this only when something is about to be installed. First match wins: this request names them; the entries under `## Agent skills` or a governing `Agent extensions:` line agree on them; the project's docs say which agents the team uses; else ask once: "Which coding agents should these extensions be available to?" `Claude Code` · `Codex` · `Both` · another one. Recommend `Both` when the project's files show work in both, else the agent you are. A skills folder alone proves nothing, installers create and leave them. Never widen one agent's choice to another. No answer → install nothing, record it as postponed.

**Install** each pick from the repository root: `npx skills add <owner>/<repo> --skill <skill> -a <agent> -y`, one `-a` per agent (`-a claude-code -a codex`), never `-g` unless asked. Without `--skill` every skill in that repo comes along. Then check it is on disk where each agent reads it.
<!-- INSTALL-TARGET:END -->

No `npx` → give the engineer the command and record it as postponed. Connecting an MCP server is their step, once per agent (command in *Portability*), so point them there.

## Step 5: Record

`AGENTS.md` may not exist yet, and `/audit` and `/sync` own it, so the spec carries the answer. Add one line to `## Follow-up`, only the parts that apply:

```markdown
- [ ] Agent extensions: installed `<skill>` (`<owner>/<repo>`, `<skills-dir>/<skill>/`, <agents>) · declined <tool> · postponed <tool> · MCP recommended, not connected: <server> · MCP connected: <server> (<agent>)
```

`installed` only when the skill is on disk, with each agent it was installed for (and its folder, when they differ). `connected` only when its tools are available to you, naming only your agent. Never a key, token or connection value. `declined` means don't offer again; a skipped panel or `Not now, later` is `postponed`. Installed skills that shaped the design also go in **Implementation skills**.
