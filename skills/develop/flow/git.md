# Develop: git handling

Read this when the nearest `AGENTS.md` `## Git` block says `integration: on`, or the engineer asked for a git action. **Integration `off` or absent** → do only the exact action they asked for, under the same safety rules, and nothing else.

Settings: `integration`, `branch prefix` (default `feat/`), `commit` (`per-milestone` default, `end-of-build`, or `manual`). What the engineer says now wins over them. Branches and commits are offers with a recommendation. No answer → the operation does not happen, and nothing that depends on it does either. **Never push, open a PR or merge here**: that is `/document`'s job, confirmed.

## Know the repository first (read only)

- Which repo owns the code you'll touch: `git rev-parse --show-toplevel` from that folder. It may be a parent monorepo, a submodule or a separate repo. Never init inside an existing one.
- Current branch, `git status --porcelain` (**keep this list: it is what existed before you**), `git worktree list`, and ahead/behind of its upstream when it has one.
- The default branch, per *Freshness* in `SKILL.md`. Never assume `main`.

**No repo at all, integration on** → `git init` at the project root (the backup for `/audit`, which normally did it). Then offer a first commit: check that `.gitignore` covers dependencies, build output and env files, show the list of files, and stage only what the engineer confirms.

## Never, unless the engineer asks for exactly this and knows what is lost

`reset --hard`, `clean`, `restore` or `checkout --` on changes you did not make, `branch -D`, `switch -C`, stash of someone's work, amend, rebase or other rewriting of commits you did not make this session, force push, `--no-verify`, or settling a conflict by dropping one side. Show the conflict and ask.

## Branch (before building)

| Where you are | Do |
|---|---|
| The default branch | Offer `<prefix><feature-slug>` (kebab case, e.g. `feat/accounts-sign-in`; `fix/`, `refine/` when it is not a feature). Uncommitted changes come along: say so. Building on the default branch is only their explicit choice |
| A branch for this feature (its name, its commits, or the engineer says so) | Reuse it, also when another agent started it |
| A branch for other work | Say whose work it looks like. Offer a new branch from the default branch (recommended) or staying |
| This feature's branch exists but you are elsewhere | Offer to switch |
| The engineer named a branch | Use that one, after the checks below |

- Follow the naming the repo's existing branches show when no prefix is recorded.
- **Switch only when nothing can get lost or tangled**: no uncommitted changes that belong to other work, and the branch is not checked out in another worktree. Otherwise stop and offer: they commit or stash it, you work in the worktree that has the branch, or you stay.

## Commit (as milestones land, per `commit`)

- `per-milestone` → a milestone landed and its checks pass: **offer to commit** just its files.
- `end-of-build` → one commit when the build lands.
- `manual` → never stage or commit; the engineer does.

**Before staging**, compare with the list you kept. Other edits present, even in the same file → inspect active commit hooks (configured hooks and `git rev-parse --git-path hooks`) and the tools they call. A formatter might stage a whole file. If a hook could include unrelated edits or you cannot tell, stop before staging and ask. Never bypass a hook.

**Stage by name.** Include your scope and spec ticks. Never `git add .`, `-A` or `commit -a`. Leave out secrets, env files, build output (`node_modules`, `bin/`, `obj/`, `.next`) and config you did not mean to change.

| The file | Nothing staged by others | Others' work is staged |
|---|---|---|
| Only your changes | `git add -- <file>`, then commit | `git add -- <file>` if it is new, then `git commit -m … -- <your files>`. Their staged work stays staged |
| Mixed with changes that are not yours, separate hunks | Stage your hunks only (`git apply --cached`), then a plain `git commit` | Leave it uncommitted and ask |
| Mixed, and you can't tell the hunks apart | Leave it uncommitted and ask | Same |

- **`git commit -- <file>` takes the whole file from the working tree, not what you staged.** Never use it, or `git add`, on a mixed file. A file that is partly staged is mixed.
- **Right before the commit** look again: `git status --porcelain`, then `git diff --cached` (`git diff HEAD -- <files>` for a commit by path), scanned first (*Scan first* in `SKILL.md`). Something in it is not yours, or a file changed since you last read it → don't commit, ask. Never unstage or stash their work to make room.
- A hook fails → report it, fix only what is yours.
- **After committing**, scan then compare `git show --format= HEAD` with the approved changes and check the remaining staged and unstaged edits. Any mismatch → stop, report it and ask before rewriting history.

**Message**: a one line Conventional Commit subject, no prose body (the why lives in the spec and the PR), unless the project has its own convention. Type from the work (`feat`, `fix`, `refactor`, `test`, `chore`), optional scope, imperative summary: `feat(auth): add session persistence`.

**Attribution**: the project's rule, else your own client's standard trailer when it has one, else none. Name only the agent that really did this work: never copy a name or model from an earlier commit or an example, and never credit yourself for another agent's or a person's part.

Commit only what landed and passed its checks, never a half done milestone as if it were finished.

## Report

One line in the `/develop` summary: the branch, and what you committed (`feat(auth): … · 3 commits`) or that commits are `manual`. Add what you left uncommitted that was not yours. Integration off → say nothing about git unless they asked for an action.
