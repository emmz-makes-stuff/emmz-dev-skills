---
name: finish
description: Take a built OpenSpec change from "last section landed" to "ready for the user to merge" — whole-change self-review, Claude's review posted to the PR as inline threads, triage of every finding (fix as a new section, defer to a tech-debt issue, or drop), ready for review, the user's own review, and — only once the PR carries the approval label — /openspec-archive-change, push, mirror sync, request responses, and the archived line. Re-entrant: each run works out where the change is and does the next step. Never merges. Use when the user says "/emmz:finish", "finish the change", "wrap this up", "archive it", "it's approved", or when the build loop's last section lands.
---

# Finish: from last section to ready-to-merge

The end of a change has several stages, some of which wait on the user. This skill reads where the
change is and does the next stage, so it is safe to run again at any point. All GitHub operations
follow `/emmz:github`. **It never merges the PR.** The user always merges.

## 1. Find the change and where it is

Find the change as `/emmz:pickup` does: the branch `change/<n>-<name>` (or `change/<name>`), else
ask. Look for its `.github.json` in `openspec/changes/<name>/`, **and** in
`openspec/changes/archive/*/` (an archived change on this branch, not yet merged). Read it,
`tasks.md` and the newest devlog note. Then `git status` and `git fetch`.

- Dirty tree or unpushed commits: say so and stop. Section work commits through the build loop,
  not here.
- Remote branch ahead: `git pull --ff-only` first.

Get the PR's state (`/emmz:github` → PR state), its unresolved review threads, and its top-level
comments and review bodies. Then pick the stage. The first row that matches applies:

| State | Stage |
|---|---|
| PR merged | **Done.** Nothing to do. Stop. |
| Archived, but the approval label is gone or there's new review feedback | **F. Reopen** |
| Archived | **Done.** Tell the user the PR is ready to merge. Stop. |
| Unticked tasks in `tasks.md` | **Not done.** Say which section is next; build it with the loop (`/openspec-apply-change`). Stop. |
| Fix tasks ticked whose threads are still unresolved | **B0. Close fixed threads** |
| No `review-claude` devlog note | **A. Claude review** |
| Unresolved review threads, or unanswered top-level feedback | **B. Triage** |
| PR is a draft | **C. Ready for review** |
| PR not labelled `approved` (the repo's approval label) | **D. Waiting on the user** |
| Labelled `approved` | **E. Archive** |

After each stage, check the state again and carry on, unless the stage says stop.

## A. Claude review

1. Self-review the whole change, `git diff <base>..HEAD`. The base is the `Base:` in the `started`
   note, else `git merge-base origin/<default branch> HEAD`. Look for duplicated abstractions,
   leftover scaffolding, cross-section drift, and whether the spec is genuinely satisfied. **Don't fix
   anything here.** List what you find; it's triaged in B with the review's findings.
2. Run the `code-review` skill on the PR with `--comment`, so each finding lands as an inline review
   thread.
3. Write a devlog note, slug `review-claude`: how many findings, a one-line verdict, the PR link, and
   the self-review's findings in full (they have no thread to live in). Commit and push it. This note
   is what marks stage A as done.

## B0. Close fixed threads

Each fix task names the thread it fixes. For each fix task that's ticked and whose thread is still
unresolved: reply `Fixed in <sha> (section <N>).`, with the sha of the section commit that ticked it,
and resolve the thread. This is the only place threads are replied to as fixed; the build loop doesn't
do it.

## B. Triage

Gather everything waiting: unresolved review threads; top-level PR comments and review bodies from the
user since the PR went ready for review that haven't been answered; and the self-review findings in the
`review-claude` note that haven't been triaged yet. Show the user each one, with your recommendation, as
a short list, and agree a disposition for each:

- **Fix.** Add a fix section to `tasks.md` (`## N. Review fixes: <theme>`, grouping related
  findings), with each task naming its thread (URL) or "self-review" or the comment it answers.
- **Defer.** File a `tech-debt` issue (`/emmz:github` → File a follow-up or tech-debt issue). On a
  thread, reply `Deferred to #<m>.` and resolve it; on a top-level comment, reply the same way.
- **Drop.** Only with the user's agreement. Reply with the reason, and resolve.

A thread or comment that's a question for the user's *own* answer, not a finding, is answered where
it is, and a thread is left for them to resolve.

Record the dispositions in a devlog note (`## Next`: the fix sections, or C if there are none), push,
and sync the mirror. With fix sections, **stop**: the section loop builds them, and the next
`/emmz:finish` closes their threads (B0).

## C. Ready for review

1. Write the change-done devlog note: the review outcome, what was fixed, deferred or dropped (with
   issue numbers), and anything parked for a later change. `## Next`: waiting on the user's review
   and the approval label.
2. Commit, push, sync the mirror.
3. Mark the PR ready for review and post the lifecycle line (`/emmz:github` → Pull request).
4. Tell the user it's ready for their check, with the PR link. Raise it in Panopticon or send a push
   notification if either tool is available. **Stop.**

## D. Waiting on the user

Say plainly: *"#<pr> is waiting on your review. Comment on anything you want changed, or add the
`approved` label when you're happy, then run `/emmz:finish` again."* **Stop.**

## E. Archive

Only with the approval label on the PR. Check it again right before archiving.

1. Run the `openspec-archive-change` skill for the change. Choose to sync specs when it offers
   (recommended). If it reports a sync blocker or a collision, stop and show the user.
2. Commit everything it changed, and nothing else, as one docs-only commit:
   `docs(<name>): archive change (#<n>)`. Everything it touches is under `openspec/`, so it doesn't
   clear approval. If anything outside `openspec/` changed, stop and ask.
3. Push. Sync the mirror one last time, reading `tasks.md` from the archived folder. Post the
   archived lifecycle line.
4. **If the issue is a `request`** from another repo: post the response (`/emmz:github` → Requests
   to other repos). Every item in "What to send back" must be answered. If a value isn't known, stop
   and ask. Don't close the request yet: `Closes #<n>` in the PR closes it on merge. Tell the user
   which repo and issue it will unblock once merged.
5. Report:

```
## Ready to merge

PR:       #<pr> <url>   (approved)
Issue:    #<n> closes on merge   <+ folded-in issues>
Archived: openspec/changes/archive/<dated-name>/   specs synced: <capabilities | none>
Deferred: #… | none
Request:  response posted on <owner/repo>#<m> | n/a

Merge it when you're ready. I won't.
```

## F. Reopen

The change was archived, then the user took the approval label off or left new feedback. Undo the
archive so the feedback goes through the normal stages:

1. Tell the user what you found, and that you'll un-archive. Wait for a yes.
2. `git revert --no-edit <archive commit>`: this restores `openspec/changes/<name>/` and the specs as
   they were. Push.
3. If a request response was posted, reply on it: `Superseded: the change reopened. A new response
   will follow.`
4. Carry on: the state is now B (triage the new feedback).
