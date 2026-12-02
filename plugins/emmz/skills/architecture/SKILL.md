---
name: architecture
description: Turn captured requirements into technology decisions — platform, language(s), frameworks/libraries, datastore, hosting, tooling, the exact build/test/format/lint gate commands, and the dependency log (docs/dependencies.md: every SDK, CLI and login the project needs) — opinionated but evidence-backed, recorded in docs/ARCHITECTURE.md, then hand off to /emmz:setup and /emmz:start. Use after discovery/openspec-explore: "decide the stack", "make the architecture decisions", "choose platform/language/framework". Needs captured requirements and undecided tech; if there are none, run /emmz:discovery first. Also runs mid-change, in a scoped mode, when a change needs a framework, library, tool, SDK, service or login the project doesn't have yet: the build loop stops on it, or /emmz:start finds one in design.md. That decision is logged, added to docs/dependencies.md and make deps, and posted as an architect comment on the change's GitHub issue.
---

# Architecture — deciding the how

Discovery gathered *what* while deciding nothing about *how*. Now make those deferred calls with the
user, each one argued from the requirements rather than picked by habit, and record them in
`docs/ARCHITECTURE.md`: the project's one place for "what have we already decided". Setup reads its gate
commands from there, and every change's proposal treats it as binding.

Two modes:
- **Greenfield**: the stack is still open. The preconditions and procedure below.
- **Mid-change**: one change needs one new thing. See [Mid-change mode](#mid-change-mode).

## Preconditions

1. `openspec/` exists. If not → `openspec init` first.
2. Requirements have been captured (`docs/DISCOVERY.md` from discovery, or `openspec-explore`). If not →
   `/emmz:discovery`.
3. The tech is still open (no `docs/ARCHITECTURE.md`, `design.md ## Decisions` or ADRs covering it). If
   it's already decided → `/emmz:setup` if the repo isn't set up, else `/emmz:start`. A repo whose decisions
   live only in older changes' `design.md` files can have them gathered into `docs/ARCHITECTURE.md` here,
   without re-deciding anything.

## Stance

- **Recommend, don't list.** For each decision: credible options, trade-offs *against these
  requirements*, a clear recommendation, and the alternatives rejected.
- **Evidence over taste.** Verify checkable claims (a library's fit, a platform limit, maturity) rather
  than asserting them.
- **Push back once, then defer.** If the user leans a way you think is wrong, say so plainly with the
  risk. If they hold their position, record their decision with their rationale and your flagged
  trade-off.

## Procedure

1. **Gate** on the preconditions.
2. **Read the requirements** — `docs/DISCOVERY.md` when it exists. Every recommendation must trace to an
   outcome, constraint, or scope line.
3. **Decide one call at a time:** platform, language(s), frameworks/libraries, datastore,
   hosting/deploy, core tooling. Don't over-decide; leave genuinely deferrable details for later.
4. **Settle the gate commands** (below).
5. **Log the dependencies** (below).
6. **Record** (below).
7. **Hand off to `/emmz:setup`**, then `/emmz:start` for the first change.

## Gate commands — no stack is decided until these are

`/emmz:setup` wraps them in a Makefile, but it can only wrap what you decided. For each stack pin down:

- the **exact** build, test, format and lint commands, including working directory or prefix
  (`npm --prefix web run build`, not "we'll use vite");
- that each runs **non-interactively** and **exits non-zero on failure**;
- that the formatter has a **check mode** (`dotnet format --verify-no-changes`, `prettier --check`);
- lint only where it is genuinely distinct from the formatter or build;
- for multi-stack projects, a short **stack name** per stack (`web`) used as the target prefix.

A toolchain that can't offer a clean non-interactive gate is evidence against it — raise it while the
decision is still open.

## Dependencies — log everything the work needs

Every decision above pulls in things that must exist on the machine: SDKs and runtimes, package
managers, CLI tools (the gate commands' own tools, `openspec`, `gh`, cloud CLIs), local services (a
database, Docker), and the **logins** they need (`gh auth`, cloud credentials, a package registry
token). Log them in **`docs/dependencies.md`**, the single repo-level list that `/emmz:setup` verifies
and turns into `make deps`. If the file exists, update it — add new rows, adjust versions, never drop a
row a still-used tool depends on.

```markdown
# Dependencies

<!-- Maintained by /emmz:architecture; verified by `make deps`. -->

| Tool | Why | Version | Check | Auth check | Install / auth |
|---|---|---|---|---|---|
| dotnet | build, test | >=10.0 | `dotnet --version` | — | `brew install dotnet` |
| openspec | change tracking | any | `openspec --version` | — | `npm i -g @fission-ai/openspec` |
| gh | PRs, releases | any | `gh --version` | `gh auth status` | `gh auth login` |
| aws | deploy | v2 | `aws --version` | `aws sts get-caller-identity` | `aws sso login` |
```

- **Check** and **Auth check** must be non-interactive commands that exit non-zero on failure; they
  become the `make deps` recipe verbatim. Write `—` where there is nothing to authenticate.
- **Version** is the constraint the decisions rely on, not whatever happens to be installed.
- **Install / auth** is what to run on a fresh machine. Prefer the platform's package manager; say which
  platform if it matters.
- Only what building, testing, running or deploying *this* project needs — not personal editor tooling.
- Never record a secret. Record how to authenticate, not the credentials.

## Recording

- **`docs/ARCHITECTURE.md`** — every decision: the choice, why (tracing to `docs/DISCOVERY.md`),
  alternatives rejected. The gate commands verbatim, in a table setup reads. If the file exists, update
  it; never drop a decision still in force (a reversed one is struck through, with a pointer to what
  replaced it).

  ```markdown
  # Architecture

  <!-- Maintained by /emmz:architecture. Binding on every change; read by /emmz:setup. -->

  ## Decisions

  ### Platform
  **Choice:** … **Why:** … **Rejected:** …

  ### Language / Framework / Datastore / Hosting / Tooling
  …

  ## Gates

  | Stack | Gate | Command |
  |---|---|---|
  | — | build | `dotnet build --nologo` |
  | — | format | `dotnet format --verify-no-changes` |
  | web | build | `npm --prefix web run build` |

  ## Later decisions

  - 2026-12-02 · <thing> · <one line: what and why> · change `<name>` (#42) · `devlog/<file>`
  ```
- **ADRs** for the foundational, hard-to-reverse calls only (platform, primary language, core framework,
  datastore, hosting model): `docs/adrs/ADR-NNNN-<slug>.md`, or the repo's existing convention. Don't
  write one per library.

## Mid-change mode

A change in flight needs something new: a framework, library, tool, SDK, service or login that isn't in
`docs/dependencies.md`. The build loop stops on it, or `/emmz:start` finds one in `design.md`. Decide that one
thing with the user, in the same stance as above, then make the repo and the issue record it.

1. **Frame it.** The change and its issue, the section and task that need it, and what it's needed for. Read the
   project's existing decisions first: `docs/ARCHITECTURE.md`, this change's `design.md ## Decisions`, the ADRs,
   and `docs/dependencies.md`. A new thing should fit them, or say plainly what it changes.
2. **Decide.** Credible options, including "do without" (a few lines of our own code, or something already in the
   project). Check the claims that matter for a new dependency: maintained, licence, size, and whether it fits
   the stack's version. Recommend one; push back once if the user leans elsewhere, then record their call.
3. **Record it in the repo:**
   - a decision devlog note (`/emmz:devlog`, slug `decision-<thing>`): what, why, the alternatives rejected, and
     the user's call if it differed from your recommendation;
   - the change's `design.md ## Decisions`: one line, since it's now a binding constraint on the rest of the
     change;
   - `docs/ARCHITECTURE.md ## Later decisions`: one line, so later changes see it; plus the `## Gates`
     table if a gate command changes;
   - an ADR only if it's foundational (a new datastore, a new framework at the core), as in greenfield;
   - a `docs/dependencies.md` row, and its line in the `Makefile`'s `deps` target. If it changes a gate
     command, update that target too.
4. **Check the machine.** Run `make deps`. Offer to install what's missing; hand any login to the user as
   `! <cmd>`.
5. **Back to the loop.** All of this lands in the current section's commit (or, from `/emmz:start`, its next
   commit); don't make a commit just for it. Carry on with the task that needed it.
6. **The architect comment**, once that commit is pushed (the section loop's push step, or the end of
   `/emmz:start`), so its link to the devlog note works. `/emmz:github` → Lifecycle and architect comments:
   posts the decision on the change's issue and adds the `architecture` label. No approval is needed on the
   issue: the decision was already made with the user. Note "architect comment pending" in the decision note's
   `## Next`, so a session cleared before the push still posts it.

## Next step

> Tech decided in `docs/ARCHITECTURE.md`, dependencies logged. Next: **`/emmz:setup`** to verify the
> dependencies, put the repo on GitHub, and add the Makefile gates and the workflow section to `CLAUDE.md`.
> Then **`/emmz:start`** for the first change.
