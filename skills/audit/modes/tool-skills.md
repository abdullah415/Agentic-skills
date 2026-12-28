# Tool skills & MCP sweep

Only install approved agent extensions. Once manifests or governing records establish the stack, check `AGENTS.md` and governing `Agent extensions:` records per `SKILL.md`. Ignore superseded, not adopted, unlisted children, unlinked drafts and other products. Carry verified answers into Step 4. Nothing open → skip discovery. Explicit updates still require the checks below.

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

Explain conventions (skills) and live access (MCP). Ask "Want me to find Agent Skills and MCP servers for this stack?" Recommend Find for unresolved tools, otherwise Name to reuse known picks.
1. Find them → Step 2 for unresolved tools only, then Step 3 including known gaps.
2. Name them → no search. Confirm named picks with `npx skills add <owner>/<repo> --list` where practical, then apply the install rule and record.
3. Decline → record the decline only.
4. Later or no answer → record as postponed only.

## Step 2: Discover (only after `Yes`)

After consent, use one web helper per `SKILL.md` in background when possible. Return compact candidates by technology before the offer.
- Cover runtime, framework, routing, UI, database, ORM, auth, payments, email, storage, search, queues, AI and vector databases, testing, monitoring and hosting as applicable. Use public names and aliases from manifests including central NuGet versions. Never send private names, feeds or values.
- For unresolved tools reuse `docs/.agent-cache/tool-discovery/<slug>.md` under 30 days old or run `npx skills find <tool>`. Retry aliases, retain credible results, confirm via `npx skills add <owner>/<repo> --list` where practical. MCP: connector list then web. No CLI → web. Offline → disclose, postpone unresolved searches and continue to Step 3. Never invent results. Max 5 web searches and 8 pages.

## Step 3: Offer, then install the picks

Offer grouped skills then MCPs as separate multi selections with skip and decline. Report empty results. Apply the install rule above. The engineer connects MCPs per client (`claude mcp add`, `codex mcp add` or settings).

## Step 4: Record

Record picks, declines and postponed tools under `## Agent skills`, in the exact format and place `agent-prompt.md` gives.
