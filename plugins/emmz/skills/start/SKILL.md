---
name: start
description: Start a new OpenSpec change tied to a GitHub issue — read the issue as the brief (or create one if there isn't one), check it's one change's worth and not blocked, offer related follow-up and tech-debt issues to fold in, run openspec-propose, then link everything: branch change/<issue>-<name>, .github.json, the OpenSpec files committed and pushed, a draft PR that closes the issue, the task mirror on the issue, and a first devlog note. Use when the user says "/emmz:start #42", "start issue 42", "work on #42", "start a change for …", or picks a ready issue from /emmz:pickup next. For a change already in flight, use /emmz:pickup instead.
---

# Start: from issue to draft PR

One issue is one OpenSpec change. This skill wraps `openspec-propose` so that a change never exists
without its issue, branch and draft PR. All GitHub operations follow `/emmz:github`.

Input is one of:
- **`#<n>`** (or a bare issue number or URL): issue-first, the usual case.
- **A description or change name**, with no issue: the issue is created from the proposal.
- **Nothing**: run `/emmz:pickup next` and let the user pick.

## 1. Pre-flight

- `openspec/` exists, and the `CLAUDE.md` workflow section has an `emmz-setup` stamp of **0.2.0 or
  later**. Missing or older (a 0.1 repo has no GitHub setup or labels): stop, and say to run
  `/emmz:setup` first.
- `/emmz:github` → Pre-flight.
- Clean working tree, on the default branch, up to date (`git pull --ff-only`). If not, say what's
  in the way and ask. Don't stash or discard anything yourself.

## 2. The issue

With `#<n>`, read it (`/emmz:github` → Read an issue as a brief), then check, in order:

1. **Open.** Closed → say so and stop.
2. **Not already started.** A local `openspec/changes/*/.github.json` naming it, a `change/<n>-…`
   branch (local or remote), or any open PR that closes it (`closingIssuesReferences`, as in
   `/emmz:github` → List issues) → it's in flight: hand over to `/emmz:pickup #<n>`.
3. **Not blocked.** List its blockers (`/emmz:github` → Blockers). Any still open → name them, and
   ask whether to start anyway. A `request` issue whose blocker is in another repo usually means "no".
   If the user says start anyway, the `started` note records it (blockers by number, and why), so
   pickup warns about them and doesn't stop.
4. **One change's worth.** If the issue clearly covers more than one change (several independent
   capabilities, or parts that could ship separately), stop and offer a split: a sibling issue per
   part, each self-contained, linked "blocked by" in the order they must land. Agree the split with
   the user. **The original issue keeps the first part**: edit its title and body down to that part.
   Create a new issue for each other part, linked "blocked by" in order, then start the original.
   Don't propose a change that covers several.
5. **Related work.** List open `follow-up` and `tech-debt` issues whose titles or bodies touch the
   same area (same files, capability or spec). Offer them to the user. Any they fold in become part of
   the brief, and the PR will close them too.

Without an issue, skip to step 3. The issue gets created in step 4, and checks 4 and 5 run there,
against the drafted `proposal.md`.

## 3. Propose

Run the `openspec-propose` skill. Give it as the request:

- the issue's title and body, and any comments that add requirements or decisions;
- the bodies of any folded-in issues, marked as such;
- `docs/ARCHITECTURE.md` as binding constraints, if it exists: the design follows its decisions, and
  anything that departs from them is a new decision for step 4;
- a suggested change name: kebab-case from the issue title (`#42 Add login with GitHub` →
  `add-github-login`).

Let it ask its own questions. Its planning boundary (no implementation) still holds; the linking
below is not implementation, so carry on with it once the artifacts are done.

## 4. Link

1. **No issue yet?** First run step 2's checks 4 (one change's worth) and 5 (related work) against
   the drafted `proposal.md`; a split or a fold-in may mean revising it. Then create the issue from it
   (`/emmz:github` → Create an issue for a change), with a priority label the user confirms.
2. **Link a change** (`/emmz:github`): branch, `.github.json`, commit, push, draft PR, mirror,
   lifecycle line. If issues were folded in, add a `Closes #<m>` line per issue to the PR body, and a
   comment on each: `🧭 Folded into #<n>`.
3. **New dependencies.** Compare what `design.md` decides to use against `docs/dependencies.md`. Each
   framework, library, tool or service that isn't there goes through `/emmz:architecture`'s mid-change
   mode: decided with the user, recorded, and posted as an architect comment on the issue. Its changes go
   in the next commit; don't make a commit just for them.
4. **First devlog note** (`/emmz:devlog`, slug `started`): the issue, branch and PR; the base
   (`Base:` in its comment line: the default branch's sha the branch was cut from, which
   `/emmz:finish` diffs the whole change against); anything folded in or split off; blockers started
   despite; decisions from the propose conversation that aren't in the artifacts.
   `## Next`: section 1, first task, via `/openspec-apply-change`. Commit it (with any step 3
   changes) and push, then sync the mirror so the issue shows the `## Next`, and post any architect
   comments from step 3 now that their notes are pushed.

## 5. Report

```
## Started

Issue:   #<n> <title>   <priority>
Change:  openspec/changes/<name>/   (<k> sections, <m> tasks)
Branch:  change/<n>-<name>
PR:      #<pr> (draft)  <url>
Folded:  #… | none        Split off: #… | none
New deps: … | none

Next: review the plan, then /openspec-apply-change.
```

Stop here. Don't start implementing. The plan is the user's to review first, and edits to it just
become another commit on the branch.
