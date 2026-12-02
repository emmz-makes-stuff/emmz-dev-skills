---
name: setup
description: Set up an OpenSpec repo for the emmz workflow — verify every dependency in docs/dependencies.md is installed and authenticated (offering to install what's missing; gh is always required), make sure the repo is on GitHub (creating a private repo under an org or account the user picks if it isn't) with the emmz labels, generate a root Makefile of gate targets plus a `make deps` check (each printing LABEL_EXIT:<n>), and add an "OpenSpec workflow" section to CLAUDE.md describing the section-by-section build loop, self-review, devlog notes, and when to stop and ask. No subagents, no hooks. Use when the user says "set up the workflow", "add the gates", "check my tools", "set up this repo for openspec", "put this on GitHub", after /emmz:architecture, after /emmz:migrate-from-dmons, or when upgrading a repo from emmz 0.1.
---

# Setup

Makes sure the machine can build the project and the repo is on GitHub, then writes two things
tailored to the repo:

- **`Makefile`** — gate targets and a `deps` target, from `templates/Makefile.template`.
- **An `## OpenSpec workflow` section in `CLAUDE.md`** — from `templates/CLAUDE-section.md.template`.

Templates are at `${CLAUDE_PLUGIN_ROOT}/skills/setup/templates/`. Fill every `{{PLACEHOLDER}}` and delete
every guidance comment (`#!!` lines in the Makefile; HTML comments in the markdown except the
`emmz-setup` stamp).

## Step 1 — Preconditions

- `openspec/` exists. If not → the user runs `openspec init` first.
- Ideally `docs/ARCHITECTURE.md` exists, or at least one change (open or archived) carries decisions. If
  neither does and there's no code, suggest `/emmz:discovery` → `/emmz:architecture` first; continue only
  if the user wants to.

## Step 2 — Detect what's already there

- **dmons scaffolding** — any of `.claude/agents/{worker*,reviewer,supervisor}.md`,
  `.claude/hooks/dmons-*.sh`, a `# dmons-config` block or `<!-- dmons-scaffold:` stamp in `CLAUDE.md`.
  If found, **stop** and tell the user to run `/emmz:migrate-from-dmons` first, then re-run setup.
- **An existing `## OpenSpec workflow` section** with an `emmz-setup` stamp → this is a re-run; you'll
  replace that section in place, keeping any hand edits the user wants kept — show the diff.
- **An existing `Makefile`** → merge: keep its other targets, add or update only the gate and `deps`
  targets. Never silently overwrite a target the user wrote.

## Step 3 — Dependencies

`docs/dependencies.md` is the list of every SDK, CLI, local service and login the project needs, written
by `/emmz:architecture` (format defined there).

1. **No file?** Build a draft from the repo — `global.json`, `.nvmrc`/`engines`, `rust-toolchain.toml`,
   `.python-version`, `pyproject.toml`, `package.json`, `docker-compose.yml`, CI workflows, the gate
   commands' own tools, `openspec`, `gh`, and any CLI the repo's scripts call (cloud CLIs). Show it and
   write it after a yes. Tell the user this file is normally the architecture step's job, so future
   changes keep it current there.
   **`gh` is always required** (emmz tracks every change as a GitHub issue and PR): if the file has no
   `gh` row or no `gh auth status` auth check, add them.
2. **Check every row:** run its Check, compare against Version, then run its Auth check. Report one
   table: ✅ ok, ❌ missing, ⚠️ wrong version, 🔒 not authenticated.
3. **Fix what's broken:**
   - **Missing or wrong version** → list the install commands and **offer to run them**. Run them only
     after a yes, one at a time, re-checking each. If an install fails in the sandbox, say so and hand it
     to the user.
   - **Not authenticated** → never attempt it yourself; logins are interactive. Give the user the exact
     command to run as `! <cmd>` (e.g. `! gh auth login`), then re-run the auth check when they say
     it's done.
4. Repeat until every row is ✅, or the user explicitly accepts a gap — then record the gap as a note in
   `docs/dependencies.md` under the table.

## Step 4 — GitHub

All GitHub calls follow `/emmz:github`; this step uses its Pre-flight, Create the repo and Labels.

1. **Remote.** `gh repo view --json nameWithOwner` succeeds → note the repo and go on. Otherwise:
   - List where it could go: `gh api user --jq .login` and `gh api user/orgs --jq '.[].login'`. Ask
     the user to pick the owner, and confirm the name (default: the folder name).
   - The repo needs at least one commit to push. If it has none, or the tree is dirty, show what
     would be committed and ask before making an initial commit.
   - Create it private and push (`/emmz:github` → Create the repo). Report the URL.
   - An existing non-GitHub remote (GitLab, Bitbucket): stop and ask. Don't add a second remote on
     your own.
2. **Labels.** Ensure the full label set (`/emmz:github` → Labels). It's idempotent; on a re-run it
   just updates colours and descriptions.
3. **Approval label.** Default `approved`. Only if the user asks for a different name, create it and
   fill `{{APPROVAL_LABEL}}` with that name.

## Step 5 — Harvest the gate commands

In order of preference:

1. `docs/ARCHITECTURE.md ## Gates` — the verbatim commands `/emmz:architecture` recorded.
   Older repos: `design.md ## Decisions` in the changes (open, then archived).
2. The repo itself — `package.json` scripts, `*.sln`/`*.csproj`, `Cargo.toml`, `pyproject.toml`, CI
   workflow files.
3. Ask the user for anything still missing.

Every gate must be non-interactive and exit non-zero on failure; `format` must be a **check**, never a
rewrite. Omit `lint` if it isn't distinct from the formatter/build. Multi-stack: one prefixed block per
extra stack, all included in `gates`.

## Step 6 — Show, confirm, write

1. Show the full `Makefile` (or the merge diff) and the `CLAUDE.md` section. Wait for a yes.
2. Write them. Fill `{{PLUGIN_VERSION}}` from `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`,
   `{{ADR_CLAUSE}}` as ` and the ADRs in docs/adrs/` if ADRs exist (else empty), and `{{HITL_EXAMPLES}}`
   with the kinds of task in this project only a human can verify (UI look-and-feel, a real device, a
   third-party account) — ask if unclear. `{{DEP_CHECKS}}` comes from `docs/dependencies.md`, one line
   per row. `{{APPROVAL_LABEL}}` is `approved` unless step 4 set another.
3. Run `make deps`, then `make gates`, and report the exit lines. A failing gate here is information,
   not a reason to edit the recipe to make it pass — tell the user. (`validate` passes with a message
   when there's no active change yet, as in a greenfield repo before `/emmz:start`.)
4. **Commit and push.** Show `git status` and the diff of everything setup wrote or changed
   (`Makefile`, `CLAUDE.md`, `docs/dependencies.md`, and any uncommitted `docs/` from discovery and
   architecture). After a yes, commit as `chore: set up emmz workflow (<version>)` on the default branch
   and push. `/emmz:start` needs a clean, pushed default branch.
5. **Offer** (don't just do) to allowlist `Bash(make deps)`, `Bash(make build)`, `Bash(make test)`, …
   `Bash(make gates)` in the repo's `.claude/settings.json`, so the loop doesn't prompt.

## Upgrading from emmz 0.1

A re-run upgrades a 0.1 repo: step 4 adds GitHub, and step 6 replaces the workflow section (its stamp
shows the old version). Changes already in flight have no `.github.json`; leave them alone here.
`/emmz:pickup` offers to link each one (issue, branch, draft PR) the next time it's resumed.

## Next step

> Set up. Pick something to work on with **`/emmz:pickup next`**, or start from an issue with
> **`/emmz:start #<issue>`**. The workflow section in `CLAUDE.md` drives the build loop, and
> **`/emmz:devlog`** records notes as you go.
