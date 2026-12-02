---
name: devlog
description: Write a timestamped note to an OpenSpec change's devlog folder (openspec/changes/<name>/devlog/YYYYMMDD-HHMM-<slug>.md) — decisions and their reasons, questions, stops, section completions with gate exit lines — each ending with a "## Next" block so the newest note is always the resume point. Use when the user runs /devlog, when a decision or question comes up while building a change, when a section lands, when work stops, or when resuming a change cold ("where were we?").
---

# Devlog

`tasks.md` records *what* and *whether done*. The devlog records everything the checkbox can't hold:
why a path was chosen, what was rejected, what was asked and answered, what the gates said, and where to
pick up next.

It is a **folder of small notes**, one file per event, never edited after it is written:

```
openspec/changes/<change-name>/devlog/
├── 20260926-2215-section-1-start.md
├── 20260926-2340-decision-token-store.md
├── 20260927-0910-section-1-done.md
└── 20260927-1130-stopped-rate-limit-spec.md
```

Filenames sort chronologically, so **the last file is the current state** — its `## Next` is where work
resumes.

## Locating the change

1. If the user named a change (or an issue, `#<n>`: the change whose `.github.json` names it), use
   `openspec/changes/<name>/`.
2. If the current branch is `change/<n>-<name>` (or `change/<name>`), use that change.
3. Otherwise `openspec list --json`: exactly one active change → use it; several → ask which; none → say
   so and stop.

## Reading (resuming)

```bash
ls openspec/changes/<name>/devlog/ | tail -n 5
```

Read the newest note in full and the few before it for context. Read further back only when a note
refers to something earlier. Its `## Next` is authoritative for what happens next, alongside the first
unticked task in `tasks.md`. `/emmz:pickup` does the full resume (cross-check, pre-flight, carry on);
`/emmz:handoff` checks the newest note is good enough to resume from before the context is cleared.

## Writing a note

1. **Name it.** `YYYYMMDD-HHMM-<slug>.md`, local time from `date +%Y%m%d-%H%M`. The slug is 2–5
   kebab-case words saying what the note is (`section-3-done`, `decision-retry-policy`,
   `stopped-auth-scope`). If that exact filename exists, append `-2` to the slug.
2. **Write it** with this shape:

   ```markdown
   # <Short title>

   <!-- Issue: #42 · Section: 3 · Tasks: 3.1–3.4 · Base: a1b2c3d -->   (whichever apply; omit the line otherwise)

   <The body — terse. What happened, what was decided and WHY, what was rejected,
   questions asked and answers given, gate exit lines quoted verbatim.>

   ## Next

   - <What happens next — the next task/section, or what is being waited on.>
   - <Open questions, deferred nits, anything a cold session must know.>
   ```

3. Tell the user in one line what was written.

Create the `devlog/` folder on first use.

## When to write one

- **Started** (`started`, written by `/emmz:start`) — the issue, branch and PR; anything folded in or
  split off; decisions from the propose conversation that aren't in the artifacts.
- **Section start** (optional for small sections) — the base commit (`git rev-parse --short HEAD`) and
  the plan. The base is the scope for the section's self-review.
- **Decision** — any non-obvious choice: what, why, the alternatives rejected.
- **Question / answer** — a question put to the user, and later their answer as its own note.
- **Section done** — tasks completed, a one-line self-review verdict with anything found and fixed, the
  gate exit lines (`GATES_EXIT:0`). Written *before* the section commit so it lands in it. The user
  is expected to clear the context after it, so a cold session must be able to resume from this note
  alone. Its `## Next` carries whatever the session knows that the repo doesn't.
- **Filed or linked an issue** — a follow-up, tech-debt or request issue, or a blocker: its number
  (`owner/repo#n` if it's in another repo) and why. Often part of a decision or stopped note, not a note
  of its own.
- **Response or answer received** — values from another repo's response, or an answer to a question
  asked there, copied in full. The issue is not the record; this note is.
- **Stopped** — exactly what blocked and the question pending. The state must be resumable from this
  note alone; the session may die before the answer arrives.
- **Claude review** (`review-claude`, written by `/emmz:finish`) — how many findings, a one-line verdict,
  the PR link.
- **Change done** — the whole-change review outcome, what was fixed, deferred or dropped (with issue
  numbers), and anything parked for a later change.

## Rules

- **Append-only.** Never edit or delete a prior note. A correction is a new note that says what it
  corrects.
- **Always end with `## Next`.** A note without one breaks resumption.
- **Reasons, not just actions.** A decision without its why is a wasted note.
- **Terse.** Don't restate `tasks.md`; don't narrate routine work.
- **Quote gate exit lines**, never paraphrase a result as "tests pass".
- **Issue numbers, not just links.** Write `#42` or `owner/repo#12`, so the note still makes sense if
  GitHub isn't to hand.
- **Legacy `DEVLOG.md`.** A change that already has a single `DEVLOG.md` keeps it as history; write
  new notes to `devlog/` and never convert the old file.
