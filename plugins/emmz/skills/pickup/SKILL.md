---
name: pickup
description: Resume work on an OpenSpec change from its devlog after a /clear or a fresh `claude` session, or choose what to work on next. "/emmz:pickup next" lists the repo's open issues (in flight, blocked, questions, ready by priority, untriaged) and starts or resumes the one picked; "/emmz:pickup #42" resumes the change for that issue. Finds the change, answers other repos' questions first, reads the newest devlog note and its "## Next", checks it against tasks.md, git and GitHub (remote branch, blockers and their responses, answers to questions, PR state), links a 0.1 change that has no issue yet, runs the repo's pre-flight, then carries on. Use when the user says "pickup", "pick up from the devlog", "resume", "carry on", "where were we?", "what's next?", "what should I work on?", or starts a session on a change/… branch with no other instruction.
---

# Pickup: resume a change, or choose the next one

The devlog's newest note is the resume point. It was written on the assumption that the context would be cleared
(by the section loop's context check, or by `/emmz:handoff`), so trust it over guesses. Still verify it against `tasks.md`,
git and GitHub before acting. All GitHub operations follow `/emmz:github`.

Input is one of:
- **nothing**: the current branch's change, else ask;
- **`#<n>`** (or an issue number or URL): the change for that issue;
- **a change name**;
- **`next`**: list the open issues and let the user pick.

## 1. Questions from other repos first

List the questions waiting on this repo (`/emmz:github` → List open questions: any issue still labelled
`question`, open or closed). Each is another of the user's repos waiting on an answer from this one, usually about
a `request`.

- If the answer is in this repo (code, specs, `docs/`, a devlog note), answer it (`/emmz:github` → Questions between
  agents) and tell the user in one line.
- If it needs the user, put it to them, and answer once they reply.

Then carry on. With `next`, list unanswered ones in the **Questions** group instead of handling them here.

## 2. Find the change

**`next`:** list the open issues (`/emmz:github` → List issues for `/emmz:pickup next`) in their groups, and ask which
one. Then:
- **in flight** → resume it, as for `#<n>` below;
- **ready** or **untriaged** → hand over to `/emmz:start #<n>`, and stop here;
- **blocked** → name the blockers, and suggest something else unless the user insists;
- **question** → handle it as in step 1.

An untriaged issue picked here gets a priority label the user confirms, before it's started.

**`#<n>`:**
- A local `openspec/changes/*/.github.json` with `"issue": <n>` → that change.
- Otherwise a remote branch `change/<n>-…` (`git ls-remote --heads origin 'change/<n>-*'`) → check it out and use the
  change on it. This is how a change started on another machine is picked up.
- Otherwise the issue has no change yet → hand over to `/emmz:start #<n>`, and stop here.

**A change name:** `openspec/changes/<name>/`.

**Archived but not merged.** A change whose folder is already in `openspec/changes/archive/` (its `.github.json`
there names the issue, or the branch matches) is in `/emmz:finish`'s last stages: hand over to `/emmz:finish` and
stop here.

**Nothing:**
- If the current branch is `change/<n>-<name>` or `change/<name>`, and `openspec/changes/<name>/` exists, use that
  change and say so in one line.
- Otherwise list the active changes (`openspec/changes/*`, excluding `archive/`), or run `make changes` if the Makefile
  has it, with each one's issue number from its `.github.json`. Ask which one to resume, even if there is only one.
- If the repo has no active changes, offer `/emmz:pickup next`.

**Getting onto the branch.** The branch is the one in `.github.json`. If you're on another branch, switch only with a
clean tree; otherwise say what's uncommitted and stop. Then `git fetch` and compare with the remote:
- behind → `git pull --ff-only` (another session pushed);
- ahead → unpushed commits; say how many and go on;
- diverged → stop, and show the user both sides. Don't rebase or reset.

**No `.github.json`** (a change from emmz 0.1): say so, and offer to link it. With a yes: create its issue from
`proposal.md` with a priority the user confirms, then `/emmz:github` → **Link a change**, keeping the existing branch.
The OpenSpec files are already committed, so the commit there carries only `.github.json`. Then carry on.

## 3. Read the newest devlog note

- Notes are `openspec/changes/<name>/devlog/YYYYMMDD-HHMM-<slug>.md`. The newest is the last one by file name, not by
  modification time.
- Read the whole note. Its `## Next` block is the resume point. The rest gives the context: decisions, the user's answers,
  gotchas, and deferred nits.
- **If the note is `stopped-…`**, the work is blocked on the user or on another repo, and the section's work is usually
  left uncommitted on purpose.
  - Check whether the user's message answers the note's question, for example with pasted output from a human-run
    recipe.
  - If it's waiting on another repo, step 4's GitHub checks say whether that has come back.
  - If it's answered, continue from the note's "On PASS" / "On FAIL" branch.
  - If it isn't, restate the question, and any copy-paste recipe, exactly as the note gives it, then wait. Never
    decide the question yourself.
- If there is no devlog folder, fall back to `tasks.md` and `git log`, and say that you did. A legacy `DEVLOG.md` is
  history only; read its `## NEXT` if there is no `devlog/` note yet.

## 4. Cross-check before acting

- **`tasks.md`:** find the first unticked task (`- [ ]`). It should be the one `## Next` names. If they disagree, say
  how. Prefer whatever the newer evidence supports (commits, files on disk), and ask if it is still unclear.
- **Git:**
  - Branch: the one in `.github.json`.
  - `git status --short`: the tree should be clean, unless the newest note is a recorded stop or a handoff note that
    lists the uncommitted files.
  - `git log --oneline -5`: the last section commit should match the note.
- **GitHub:**
  - **The PR** (`/emmz:github` → PR state). Merged → the change is done; say so and stop. Closed
    without merging → say so and ask. Not a draft, or labelled `approved` → the change is in `/emmz:finish`'s stages;
    see step 7.
  - **Blockers** (`/emmz:github` → Blockers). Still open → this change is waiting; say on what, write a `stopped-…`
    note if the newest note doesn't already say so, and offer `/emmz:pickup next`. Stop here. Exception: blockers the
    `started` note (or a later decision note) records the user chose to start despite. Name them as a warning and
    carry on.
  - **Responses.** A blocker that has closed since the newest note: read its response (`/emmz:github` → Read a
    response), and write the values into a devlog note before going on. If the response is missing or doesn't answer
    everything in "What to send back", ask on that issue, even though it's closed (`/emmz:github` → Questions
    between agents), and stop.
  - **Answers.** If the newest note is waiting on a question this change asked on another repo's issue, look there for
    an `<!-- emmz:answer -->` comment. If there is one, record it in a devlog note and go on; if not, it's still
    waiting.
  - **Mirror.** If the issue's task mirror doesn't match `tasks.md` and the newest note, sync it. It's one-way: never
    change `tasks.md` to match the comment.
- **Notes that mention commits, files, flags or issues:** check that they still exist before relying on them.

## 5. Pre-flight

Follow the repo's own `CLAUDE.md` rules for starting or resuming a change. Typically:

- `make deps` gives `DEPS_EXIT:0`. If it doesn't, stop and offer to install what's missing. Hand any login to the user
  as `! <cmd>`.
- `make validate` gives `VALIDATE_EXIT:0`.
- Note the base commit (`git rev-parse --short HEAD`) for the section about to start.

Quote the exit lines; don't paraphrase them.

## 6. Load only what the next task needs

Read the parts of `proposal.md`, `design.md` and the delta specs that the next section touches, plus any files the
note points at. Don't reread the whole change, or every older devlog note, unless the newest one is unclear.

## 7. Report, then continue

Tell the user in a few lines:

- the change and its issue (`#<n>`, with the PR);
- what the newest note says was last done, and anything step 4 picked up (a response, an answer, commits from another
  session);
- the task you are about to start, or the question still pending.

Then continue straight into the work. Don't wait for confirmation unless a question is pending or the resume point is
ambiguous.

- **Unticked tasks** → the repo's section loop (`/openspec-apply-change` plus the `CLAUDE.md` workflow): build,
  self-review, gates, section-done devlog note, one commit, push, mirror, context check.
- **Every task ticked** → `/emmz:finish`, which works out its own stage.
