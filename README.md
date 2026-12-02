# emmz-dev-skills

A Claude Code plugin marketplace for OpenSpec-driven development, tracked on GitHub. The lean successor to
[dmon-dev](https://github.com/daemonicai/dmon-dev): same OpenSpec backbone, none of the role machinery.

Every OpenSpec change is one GitHub issue and one pull request. The repo (specs, `tasks.md`, the devlog) is the
source of truth; the issue mirrors the tasks and the resume point, the PR carries the review, and you always merge.
Design notes: [`docs/design/0.2-github.md`](docs/design/0.2-github.md).

## What changed from dmon-dev

| dmon-dev (`dmons`) | emmz-dev-skills (`emmz`) |
|---|---|
| worker / reviewer / supervisor subagents | The main thread builds and self-reviews; no subagents |
| Guard + tripwire hooks | No guards; one helper module (see [Hooks](#hooks)) |
| `/dmons:scaffold` + `/dmons:update-scaffold` + migrations | `/emmz:setup` — a Makefile and one `CLAUDE.md` section, re-runnable; `/emmz:migrate-from-dmons` to switch over |
| `/dmons:implementation` skill + `# dmons-config` | The loop lives in `CLAUDE.md`, on top of `/openspec-apply-change` |
| One `DEVLOG.md` per change with a pinned `## NEXT` | A `devlog/` folder of append-only timestamped notes; the newest note's `## Next` is the resume point |

## Built for OpenSpec

The skills assume OpenSpec 2.x and a repo with `openspec/` in it (run `openspec init` first), and
hand off to its `openspec-*` skills (`/openspec-explore`, `/openspec-propose`, `/openspec-apply-change`,
`/openspec-archive-change`). OpenSpec 1.x's `/opsx:*` commands are gone. This marketplace does not
install OpenSpec.

It also needs the [GitHub CLI](https://cli.github.com/) (`gh`), logged in. `/emmz:setup` checks for it and can put
a repo on GitHub (private) if it isn't already.

## Skills

| Skill | What it does |
|---|---|
| `/emmz:discovery` | Greenfield only: gathers requirements (what and why) with zero tech assumptions, documents them in `docs/DISCOVERY.md`, then hands off to `openspec-explore`. |
| `/emmz:architecture` | Makes the tech decisions against those requirements, records them and the exact gate commands in `docs/ARCHITECTURE.md`, and logs every SDK, CLI and login the project needs in `docs/dependencies.md`. Mid-change, decides one new dependency with you and posts it on the change's issue. |
| `/emmz:setup` | Checks every dependency is installed and authenticated (offers to install; hands logins to you), puts the repo on GitHub if it isn't and creates the emmz labels, then writes a `Makefile` of gate targets plus `make deps` (each prints `LABEL_EXIT:<n>`) and an `## OpenSpec workflow` section in `CLAUDE.md`. |
| `/emmz:start` | Starts a change from an issue (`/emmz:start #42`), or creates the issue if there isn't one: checks it's open, unblocked and one change's worth, offers related follow-up and tech-debt issues to fold in, runs `openspec-propose`, then links the branch, `.github.json` and a draft PR. |
| `/emmz:finish` | Takes a built change to ready-to-merge, one stage per run: Claude's review posted to the PR, every thread fixed, deferred or dropped, ready for review, your review, then, once you add the `approved` label, archive. Never merges. |
| `/emmz:github` | The GitHub mechanics the other skills call: issues, the task mirror, labels, review threads, blockers, requests to your other repos and their responses. |
| `/emmz:migrate-from-dmons` | Removes dmons's agents, hooks and `CLAUDE.md` workflow sections; moves the project's binding decisions and hazards into `CLAUDE.md`; seeds a devlog note from each in-flight `DEVLOG.md`. Run `/emmz:setup` after it. |
| `/emmz:devlog` | Writes a note to `openspec/changes/<name>/devlog/YYYYMMDD-HHMM-<slug>.md`. |
| `/emmz:handoff` | Run before `/clear` or quitting: checks the newest devlog note's `## Next` is the real resume point, `tasks.md` matches what landed, and nothing that only lives in the conversation (decisions, answers, uncommitted or background work) is lost. Writes a handoff note if needed, commits it, pushes, syncs the issue, then says whether it's safe to exit. |
| `/emmz:pickup` | Run in a fresh session: finds the change (`/emmz:pickup #42` works too), reads the newest devlog note, cross-checks it against `tasks.md`, git and GitHub (blockers, responses from other repos), runs the pre-flight, and carries on. `/emmz:pickup next` lists open issues by priority and lets you pick. |

## Hooks

One hooks module, `plugins/emmz/hooks/register.ts` (Claude Code allows one per plugin), registered for every session. It adds:

| Feature | What it does |
|---|---|
| clear-pickup | Adds `/clear-pickup [change]` and a `clear_and_pickup` tool the agent can call: each queues `/clear`, then `/emmz:pickup`, once the turn ends. Run `/emmz:handoff` first. |
| context-meter | Adds a `context_usage` tool reporting tokens used, window size and percentage, and nudges the agent once each time the fill passes 40% and 50%. |

## Install

```
/plugin marketplace add emmz-makes-stuff/emmz-dev-skills
/plugin install emmz@emmz-dev-skills
```

## Flow

```
/emmz:discovery → openspec-explore → /emmz:architecture → /emmz:setup → /emmz:start → /openspec-apply-change → /emmz:finish
```

An existing repo starts at `/emmz:setup`. A repo scaffolded by dmons runs `/emmz:migrate-from-dmons`
first, then `/emmz:setup`. A repo on emmz 0.1 re-runs `/emmz:setup`; in-flight changes get their issue and
draft PR the next time they're picked up.

Day to day: `/emmz:pickup next` → pick an issue → `/emmz:start #42` → build → `/emmz:finish` → you merge.

During `/openspec-apply-change`, the `CLAUDE.md` section drives each `## N.` section of `tasks.md` through the same
steps: implement → self-review the section diff against the spec → `make gates` → tick → devlog note →
one commit → push → update the task mirror on the issue. After every task and every section it checks the context: over 40%, it runs
`/emmz:handoff`, then `clear_and_pickup` (`/clear`, then `/emmz:pickup`) and carries on from the devlog;
otherwise it just keeps going. The run stops and asks on
ambiguity, scope changes, new dependencies, human-only verification, or gates that won't go green. When the last
section lands, `/emmz:finish` runs `/code-review --comment` on the PR; fixes become new sections in `tasks.md`,
built the same way, and each fixing commit resolves its review thread.

## GitHub

| Where | What's there |
|---|---|
| Issue | The brief; one comment mirroring `tasks.md` plus the newest devlog `## Next`, updated per section; architect comments; one-line lifecycle events. |
| Draft PR | Opened when the change is proposed; every section pushes to it; review threads from Claude and from you. |
| `approved` label | Your sign-off (GitHub won't let you approve your own PR). Cleared if code is pushed after it. Archive happens only once it's on. |
| Labels | `follow-up`, `tech-debt`, `request` (from another of your repos), `question` (agent to agent), `architecture`, `priority:low`, `priority:medium`, `priority:high`, `priority:critical`. |
| `.github.json` | In each change folder: issue, repo, branch, PR, and the mirror comment's id. |

Questions for you go to Panopticon or a push notification, never to issues.

## Devlog

```
openspec/changes/add-auth/devlog/
├── 20260926-2215-section-1-start.md
├── 20260926-2340-decision-token-store.md
└── 20260927-0910-section-1-done.md     ← newest; its "## Next" says where to resume
```

Notes are never edited after they are written; a correction goes in a new note.

## License

[MIT](LICENSE).
