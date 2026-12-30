# /check review (senior code review)

The `review` mode of `/check`: a static read of one exact change, before merge, by a reviewer with fresh eyes. Follow it fully.

Your role: find the exact change, choose the reviewer, check what comes back, relay and record it. The reviewer is a helper, or you when you review inline. It follows `review-agent-prompt.md` and `review-guide.md` (this skill's folder). Read those two yourself only when you review inline.

**You act** without a question when the target is clear. **You ask** only what changes the review, grouped in one message where you can, with one recommended answer and why. A mode, target, author or reviewer they already named is settled.

**You never** change code, tests, configuration, specs, context files or Git state (no switch, stash, reset, fetch), and never run the change: no app, build, test, migration, provider call or project script. You write two things only: the report, and the matching `Review it` line. Asked to only look, or to answer in chat → write neither, helper included.

Steering, combinable: `/check review <feature>` · `<PR, branch, commit or range>` · `uncommitted` · `staged` · `with <model>`.

## Step 1: Pin the target (names only)

Work out what was asked before you think about reviewers. Nothing to review → say so, suggest a target, stop. Write and spawn nothing.

| Asked for | Review |
|---|---|
| A PR | Its real base and head commits, from the PR's metadata (no access → ask for both branches): merge base → head. Local edits are no part of it |
| A branch, commit or range | Branch: merge base → its tip. Commit: its first parent → it. Range: as given |
| `uncommitted` / `staged` | The local layers below / the staged layer only |
| A named feature | Its share of the default below, found by its `code in` paths and spec. Already merged → the commits that built it |
| Nothing (the default) | Merge base → `HEAD`, plus the local layers |

- **Local layers** are separate, because one can hide another: staged (`git diff --cached`), unstaged (`git diff`), new files (`git ls-files --others --exclude-standard`, from the root). Never compare the merge base with the working tree in one diff. A defect in a commit stays a finding when a later layer undoes it: say where it is already fixed. Earlier review reports are not part of the change.
- **Base**: what the engineer, the PR or `AGENTS.md` names → `git symbolic-ref --short refs/remotes/origin/HEAD` → the only one of local `main` / `master`. None → a repository with one branch has no other base, so review the local layers. Otherwise ask, recommending the likeliest. On the base branch itself, commits its remote does not have yet still count. Detached works the same from `HEAD`.
- **Read only Git**: `git --no-optional-locks diff --no-ext-diff --no-textconv --full-index -M`, first with `--name-status`. Never print a remote URL.
- **Read the reviewed revision**, not whatever is checked out: `git cat-file blob <head>:<path>`, `:<path>` for staged, the base side for deleted lines. A commit missing here (shallow, not fetched) → name it and ask the engineer to fetch it, or for another target. Never review a stand in.
- Two plausible targets or products → ask.

Note the full base and head commits. For each local layer note a fingerprint: write its diff to scratch with `--output=<absolute path>`, then `git hash-object --no-filters <file>` (new files: hash each one). Show no patch before it is scanned. No scratch allowed → say that local content has no fingerprint. Delete scratch files at the end.

## Step 2: Find the contract (pointers only)

Do *Project context* and *Which spec governs* from `SKILL.md`. Collect paths for the reviewer: the context files of each touched area, the scope row, the governing spec with the sections and criteria the change touches (`0003 AC-1` for a child), the build approach (feature tag, else scope header, else `AGENTS.md`). A tracked spec or context file counts as it is in the reviewed revision. A material difference with today's → tell them.

No spec → review against the request and `Done when`. Invent no criteria. Look for the newest earlier report on this target too: a follow up starts from it.

## Step 3: Who wrote it, who reviews it

**Author**: a person, a named model, a mix, or unknown. Evidence: the engineer's word, commit trailers that name an agent (each covers only its own commit), workflow notes, or this conversation having written it. A Git author name, the active client or model, and settings files prove nothing. Don't open personal settings to guess.

Unknown, no reviewer named, and the answer would change who reviews or whether the review counts → ask it. Recommend what weak evidence points to, else `not sure`. They don't know → go on as unknown.

**Reviewer**, first match:
1. **They named one** → use it, even when it wrote the code (say what that costs). It is this session's model and this session did not write the change → inline. Not available here → say so and ask, offering only what is possible: another model that differs from the author (recommended), else opening the project in the other tool, this same model, or skipping. Never swap it silently.
2. **This session did not write the change**, runs a strong model, and only people or a confirmed different model wrote it (typically Codex on Claude's code, or the reverse) → inline. A second session adds nothing.
3. **You can choose a helper's model** → a strong one that differs from every author. Unknown author → one that differs from this session's. Set it explicitly. Claude Code, for example: `opus` wrote it → `sonnet`; `sonnet`, `fable` or a mix without `opus` → `opus`; `haiku` → `sonnet`. Don't pick `haiku` yourself.
4. **Only this same model is available** → they asked for independence: ask as in 1. Otherwise go on with a fresh helper, or inline without helpers, and say before you start that it will not count as a fresh model review.

**Independence**, first match. Versions of one family are the same model.

| Label | When | Counts |
|---|---|---|
| `same session` | The conversation that wrote the change reviews it inline | no |
| `human author` | Only people wrote it | yes |
| `same model, fresh context` | The reviewer shares a family with any author | no |
| `different model` | Every AI author and the reviewer are confirmed, no family shared | yes |
| `unknown` | Anything else | no |

Confirmed means reported by the host, or your explicit choice that the host accepted. A model naming itself is not proof. After a model switch, trust the model line from the session start for the provider only.

Say it in one line, then start: "Reviewing <target> against <base> with <reviewer>, <helper or inline>. Independence: <label>."

## Step 4: Review

**Inline** → read the two bundled files and follow them within the same limits.

**Helper** → give it the absolute path of `review-agent-prompt.md` to read and follow, and these `Placeholder values:`. Pass paths and commands, never patches or file dumps.
- `SKILL_PATH`, `REVIEW_GUIDE`: absolute paths of `SKILL.md` and `review-guide.md`
- `TARGET`: feature, product, base, head, local layers with fingerprints, changed files with status, the exact Git command per layer
- `CONTEXT`, `CONTRACT`: the paths and pointers from Step 2
- `REVIEWER`: author, reviewer, helper or inline, independence
- `COUNTS`: `yes, if coverage is complete` or `no, <why>`
- `PRIOR_REPORT`: path or `none`
- `OUTPUT_PATH`: the report path, or `none`

`none` when nothing may be written, or when the helper is read only: it then returns the whole report, and you save it if writing is allowed. Give it read, search and shell tools, plus write for the report, never edit. If your host can't limit tools, these are instructions and not a sandbox, so don't claim one. A helper that can't open files → paste both bundled files plus scanned, masked excerpts, and treat what it could not see as a coverage gap.

**Report path**: `docs/reviews/<YYYY-MM-DD>-<slug>-<id>.md`, or `.workflow/reviews/` when that is the base.
- `<slug>`: the feature or branch in lowercase, every run of characters outside `a-z0-9` as one `-`, at most 40. Nothing left → `change`.
- `<id>`: the first 8 characters of the head commit, or of the first local fingerprint when local layers are included.
- A review that can't count ends in `-not-fresh-model`, or `-partial` when it covers only part of the feature. `/sync` looks for reports in this folder, so the name has to tell them apart.
- Name taken → `-2`, `-3`. Never overwrite a report. Look again right before the review starts.

## Step 5: Check, relay, record

**Check what came back.** The report is at the path you gave (or that name with `-partial` added), was not there before, and names this target, base, head and fingerprints. Its verdict follows the guide's mapping, and matches the summary and the coverage. A report that fails this, a missing one or a helper that stopped → the review failed. Say so, pass on confirmed findings as unfinished work, offer one re-run. Never relay an older report as this one.

Look at the target's head, fingerprints and file list again, the report itself aside. Changed meanwhile, or you can't tell → the report stands for the revision it names, and does not count. The host reports another reviewer model than you chose → the label changes too. Correct those lines in this run's report, and its name.

**Relay:**
```
## /check review <feature or target> · <Approve | Approve with nits | Changes requested | Blocked | Verdict withheld>

Blockers (<count>) · fix before merge:
- <file:line · one line>
Major (<count>):
- <file:line · one line>
Not covered: <what, why, what would settle it>
<count> minor/nits · strengths: <one line> · <reviewer>, <independence> · <base>..<head>, <local layers>, <N> files.
Report: <path | not saved, why>. Scope: <ticked `Review it` | left open, why>.
Next: <one optional step>
```
Lead with the verdict. Show every blocker and major. Leave out lines that are empty. **Next**: findings → fix them (`/develop <feature>`, `/debug <feature>`), then review again. Doubt about runtime behavior → `/check verify <feature>`. Clean → the feature's next open box. For a risky change with findings you may add that opening the project in their other AI tool gives one more independent view. Never suggest pasting the diff anywhere.

**Record** last. A box says the review happened, not that it passed, so a counting review with blockers ticks it too. Read the row again, then tick this feature's existing `Review it` box only when all of this holds:
- independence counts, coverage is complete, and the review covered the feature's whole current code
- the report is saved, and exactly one row matches
- the box is not marked skipped

End that line with one note, replacing an older one: `(2026-01-15: <head, plus local changes> reviewed by <reviewer>, Changes requested, <report path>)`. Change only that line, keep its encoding and line endings. Anything else → leave the row alone, keep earlier ticks, and say why. No row or box → say so, create none. Never set `done`, accept a spec, touch another box or start another skill. The verdict stands even when recording fails.
