# Tool skills & MCP sweep

Run it once the real stack is known from the manifests. Agent extensions the engineer picks are the one thing `/audit` may install.

An `Agent extensions:` line in the `## Follow-up` of a spec that governs this product (*Governing records* in `SKILL.md`, so never a superseded, not adopted, draft or other product's one) is an answer `/architect` already got. Its `declined` tools count as declined and its `installed` skills as installed once found on disk: record them per Step 4 and ask only about the rest, `postponed` and since removed ones included. Nothing left → no question.

## Step 1: Ask first (the consent gate)

<!-- TOOL-CONSENT:START (identical in /architect, /audit and /sync; edit all or none) -->
**Asking is mandatory. Searching is not.** Nothing is searched, fetched, installed, or spawned for Agent Skill and MCP discovery until the engineer has picked. Offer four choices: find them for me, I will name the ones I want, no and record the decline, or not now. Only the first may run a search command. Never silently skip the offer, and never run a search before the engineer agrees to one.
<!-- TOOL-CONSENT:END -->

Say briefly why: an Agent Skill teaches the agent a tool's real conventions, an MCP server gives live access to the real system. Then ask:

- **question**: "Want me to find Agent Skills and MCP servers for this project's stack?"
- **header**: "Agent skills"
- **options**:
  1. `Yes, find them for me` (recommended): "I'll search for what this project uses. Nothing installs without your pick."
  2. `I'll name the ones I want`: "I'll add exactly those. No searching."
  3. `No, skip it`: "Build without them. I'll record the decline so nothing offers them again."
  4. `Not now, later`: "I'll note them as postponed so you can add them when you want."

`Yes` → Steps 2 to 4. `I'll name the ones I want` → no search: confirm each with `npx skills add <owner>/<repo> --list` where practical, install only those per Step 3, then Step 4. `No, skip it` → only record the decline per Step 4. `Not now, later` or no answer → only record the tools as postponed.

## Step 2: Discover (only after `Yes`)

The registry CLI needs Node.js. Without `npx`, or offline, use web search if you have it; otherwise say discovery was not possible, list the tools worth a manual look, and finish the audit. Never present a candidate you did not find.

- Build a `TOOL_DISCOVERY_SET` first, covering every layer the project really uses: runtime, framework, router, styling or UI kit, database, ORM, auth, payments, email, storage, search, queues, AI or vector DB, testing, observability, hosting. Include public package names and common aliases from the manifests (npm, NuGet with `Directory.Packages.props`, PyPI, Go modules and so on). Search with public names only: never a private package, feed URL, company name or config value.
- **Run it in the background.** Hand the set to one web helper (*Helpers* in `SKILL.md`, with its fallbacks). It returns ONLY the compact candidate list, grouped by technology, minus installed and declined. Greenfield: start it right after the consent pick and collect it just before the offer.
- For each item not covered by an installed skill, a connected MCP or a decline in `AGENTS.md`: run `npx skills find <tool-or-package>`; if weak, retry aliases; collect every credible candidate and confirm with `npx skills add <owner>/<repo> --list` when practical. MCP servers: your connector list first, else search `"<tool>" "MCP server"`.
- Max 5 web searches and 8 fetched pages total, official registry and docs first. Reuse `docs/.agent-cache/tool-discovery/<slug>.md` if under 30 days old.

## Step 3: Offer, then install the picks

- Offer Agent Skills as one panel allowing several picks: "Install relevant Agent Skills for this stack?", every found skill grouped by technology, plus skip and decline. Then MCPs separately: "Optional MCP servers that could help this stack", same shape. Found nothing? Say so and move on.
- Connecting an MCP server is the engineer's step, once per agent (`claude mcp add`, `codex mcp add`, or its settings), so point them there.

<!-- INSTALL-TARGET:START (identical in /architect and /audit; edit both or neither) -->
**Which agents get it.** Settle this only when something is about to be installed. First match wins: this request names them; the entries under `## Agent skills` or a governing `Agent extensions:` line agree on them; the project's docs say which agents the team uses; else ask once: "Which coding agents should these extensions be available to?" `Claude Code` · `Codex` · `Both` · another one. Recommend `Both` when the project's files show work in both, else the agent you are. A skills folder alone proves nothing, installers create and leave them. Never widen one agent's choice to another. No answer → install nothing, record it as postponed.

**Install** each pick from the repository root: `npx skills add <owner>/<repo> --skill <skill> -a <agent> -y`, one `-a` per agent (`-a claude-code -a codex`), never `-g` unless asked. Without `--skill` every skill in that repo comes along. Then check it is on disk where each agent reads it.
<!-- INSTALL-TARGET:END -->

## Step 4: Record

Record picks, declines and postponed tools under `## Agent skills`, in the exact format and place `agent-prompt.md` gives.
