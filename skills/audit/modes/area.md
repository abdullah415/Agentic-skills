# Audit Mode: area scan (Phase 3)

1. Only a legacy `CLAUDE.md` at root → handle that first. If it stays as it is, go to step 3 without creating root.
2. Root `AGENTS.md` missing otherwise → stay in Phase 3. Create only root context first from repository facts and the root template, after shared standards answers for a new project. Skip whole repo and per workspace creation loops. Link only real files. Then continue with the named area.
3. New workspace with unrecorded standards → ask only its open questions and limit tool offers to it. Otherwise explore it: a small area directly, a large one through a `scout`.
4. Follow the AREA section in `agent-prompt.md`.
