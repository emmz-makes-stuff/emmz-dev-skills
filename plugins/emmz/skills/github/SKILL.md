---
name: github
description: All GitHub mechanics for the emmz workflow, through the gh CLI — link an OpenSpec change to its issue, branch and draft PR via .github.json; mirror tasks.md and the newest devlog "## Next" to the issue; post lifecycle and architect comments; manage labels and the `approved` label; reply to and resolve PR review threads; file follow-up, tech-debt, request and question issues; record "blocked by" links; post and read request responses; list open issues for /emmz:pickup next. Other emmz skills call it by intent ("sync the mirror", "file a follow-up"); use it directly when the user asks for any of these.
---

# GitHub

emmz 0.2 ties each OpenSpec change to one GitHub issue and one pull request. This skill is the only
place that knows how: the other emmz skills say *what* ("open the draft PR", "sync the mirror") and
follow the matching operation here. Design: `docs/design/0.2-github.md` in the emmz repo.

## Rules

- **The repo is the truth; GitHub is a projection.** Never read state back from an issue checkbox
  into `tasks.md`. The only things read from GitHub are issue briefs, the `approved` label, review
  threads, blockers, responses and questions.
- **Never merge a PR, close a PR, delete a branch, or delete an issue or comment.** The human merges.
- **Owned repos only.** Cross-repo operations (`-R owner/repo`) are for repos the user owns.
  Raising issues on other people's repos is not this skill's job.
- **Bodies go through files**, never inline shell strings: write the body to a temp file
  (`mktemp -d` once per operation) and pass it with `--body-file` or `gh api -F body=@<file>`.
- **Node IDs, not database IDs**, for GraphQL. Get them with `gh issue view <n> --json id` /
  `gh pr view <n> --json id`.
- `gh api` fills `{owner}` and `{repo}` from the current repo; for another repo, spell it out.
- On any `gh` failure: show the command and its error to the user, and stop that operation. Don't
  retry with guesses.

## Pre-flight

Before the first operation in a session:

```bash
gh auth status
gh repo view --json nameWithOwner,defaultBranchRef --jq '"\(.nameWithOwner) \(.defaultBranchRef.name)"'
```

No login: hand the user `! gh auth login`. No GitHub repo: that's `/emmz:setup`'s job (see
[Create the repo](#create-the-repo)), not something to work around.

## `.github.json`

Each change has `openspec/changes/<name>/.github.json`:

```json
{
  "issue": 42,
  "repo": "owner/thing",
  "branch": "change/42-add-auth",
  "pr": 43,
  "tasksCommentId": 1234567890
}
```

- Write fields as soon as the thing exists, so a later operation edits instead of duplicating.
- Fields not yet known are `null`.
- **Never leave it dirty.** Whenever an operation changes `.github.json` outside a commit that's
  already being made, commit it straight away on its own (`chore(<name>): update .github.json`) and
  push. A dirty `.github.json` would stop pickup, finish and handoff, which all want a clean tree.
- It's committed with the change and moves to `archive/` with it.
- A change without one is a 0.1 change: offer [Link a change](#link-a-change) to the user.

## Labels

| Label | Colour | Meaning |
|---|---|---|
| `approved` | `0e8a16` | Human sign-off on a PR (configurable, see below) |
| `architecture` | `5319e7` | Change introduced a framework/library; architect commented |
| `follow-up` | `c5def5` | Out-of-scope work found during a change |
| `tech-debt` | `d4c5f9` | Deferred fix, often from review |
| `request` | `fbca04` | Another of the user's repos needs something from this one |
| `question` | `d876e3` | An agent is waiting on an answer in this issue |
| `priority:critical` | `b60205` | |
| `priority:high` | `d93f0b` | |
| `priority:medium` | `fbca04` | |
| `priority:low` | `0e8a16` | |

**Ensure labels** (idempotent; `/emmz:setup` runs it):

```bash
gh label create "<name>" --color <colour> --description "<meaning>" --force
```

The approval label's name is `approved` unless the repo's `CLAUDE.md` workflow section names another
(`Approval label: <name>`). Use that name everywhere this skill says `approved`.

## Issues

**Read an issue as a brief** (issue-first changes):

```bash
gh issue view <n> --json number,title,body,labels,state,comments
```

**Create an issue for a change** (when explore/propose ran without one): title from the change's
`proposal.md` heading, body = the proposal's Why and What Changes sections, then a line
`OpenSpec change: openspec/changes/<name>/`.

```bash
gh issue create --title "<title>" --body-file <file> [--label <label>]...
```

`gh issue create` prints the issue URL; the number is its last path segment.

**File a follow-up or tech-debt issue.** Ask the user to confirm the priority you suggest. Body:

```markdown
<What and why, self-contained: someone reading only this issue understands it.>

**Found in:** #<parent issue> · change `<name>` · section <N> · `devlog/<note file>`
<For tech-debt from review: **Review thread:** <PR comment URL>>
```

Labels: `follow-up` or `tech-debt`, plus `priority:<level>`. Then record the new number in a devlog
note (`/emmz:devlog`).

## Link a change

Run at the end of propose (or on pickup of a 0.1 change). Given the change `<name>` and issue `<n>`:

1. Branch: `change/<n>-<name>`. Create it from the default branch if it doesn't exist
   (`git switch -c change/<n>-<name>`); if the change already lives on a `change/<name>` branch,
   keep that branch and record it as is.
2. Write `.github.json` with `issue`, `repo`, `branch`.
3. Commit the OpenSpec files and `.github.json` (`chore(<name>): propose change for #<n>`), then
   `git push -u origin <branch>`.
4. Draft PR, body file containing:

   ```markdown
   Closes #<n>

   OpenSpec change: `openspec/changes/<name>/`. Tasks and progress are mirrored on #<n>.
   ```

   ```bash
   gh pr create --draft --base <default branch> --head <branch> --title "<issue title>" --body-file <file>
   ```

5. Put the PR number in `.github.json`, then [sync the mirror](#sync-the-task-mirror) (this creates
   the comment and its id). Commit `.github.json` (`chore(<name>): link #<n> and PR #<pr>`) and push.
6. Post the lifecycle line `🧭 Proposed as change \`<name>\`, draft PR #<pr>`.

## Sync the task mirror

After each section commit is pushed, and at link and handoff. One comment per issue, edited in place.

Body:

```markdown
<!-- emmz:tasks -->
### Tasks · `<name>` · <done>/<total> sections

<tasks.md verbatim, with every heading demoted one level>

### Next

<the body of the newest devlog note's "## Next">

<sub>From `devlog/<newest note file>` at <short sha></sub>
```

Sections count as done when every task in them is ticked. With no devlog note yet (the first sync,
at link), leave out the `### Next` heading, its body and the `From` line.

- `tasksCommentId` set: `gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> -F body=@<file>`
- Not set, or that call 404s: look for an existing comment containing `<!-- emmz:tasks -->`
  (`gh api repos/{owner}/{repo}/issues/<n>/comments --paginate --jq '.[] | select(.body | contains("<!-- emmz:tasks -->")) | .id'`);
  edit it if found, else create one
  (`gh api repos/{owner}/{repo}/issues/<n>/comments -F body=@<file> --jq .id`). Save the id to
  `.github.json`.

## Lifecycle and architect comments

**Lifecycle**: one line each, posted with `gh issue comment <n> --body-file <file>`:

| Event | Line |
|---|---|
| Linked | `🧭 Proposed as change \`<name>\`, draft PR #<pr>` |
| Ready for review | `👀 Ready for review: #<pr>` |
| Archived | `📦 Archived; ready to merge #<pr>` |

**Architect comment**, once the commit holding the decision's devlog note and `docs/dependencies.md`
row is **pushed** (so the link works): what was added, why, the alternatives rejected, and a link to
the note on the branch
(`https://github.com/<repo>/blob/<branch>/openspec/changes/<name>/devlog/<file>`). Then
`gh issue edit <n> --add-label architecture`.

## Pull request

**PR state**:

```bash
gh pr view <pr> --json state,isDraft,labels,mergedAt
```

**Ready for review**: `gh pr ready <pr>`, then the lifecycle line.

**Top-level comments and review bodies** (the user's review isn't only inline threads):

```bash
gh pr view <pr> --json comments,reviews \
  --jq '[.comments[] | {author: .author.login, body, createdAt, url}] + [.reviews[] | select(.body != "") | {author: .author.login, body, createdAt: .submittedAt, state}]'
```

Anything here since the PR went ready for review, and not already answered, is review feedback.

**Approved?**

```bash
gh pr view <pr> --json labels --jq '[.labels[].name] | index("approved") != null'
```

**Clear approval**: whenever the loop pushes a commit that touches anything outside `openspec/`
*while `approved` is on the PR*, remove it and tell the user it needs re-approving:

```bash
gh pr edit <pr> --remove-label approved
```

The archive commit is docs-only and never clears it.

### Review threads

**List unresolved threads**:

```bash
gh api graphql -F owner='{owner}' -F name='{repo}' -F pr=<pr> -f query='
query($owner:String!,$name:String!,$pr:Int!){
  repository(owner:$owner,name:$name){
    pullRequest(number:$pr){
      reviewThreads(first:100){
        nodes{ id isResolved isOutdated path line
          comments(first:20){ nodes{ author{login} body url } } } } } } }' \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)'
```

Each thread is one finding. Its first comment is the finding; later comments are the conversation.

**Reply to a thread, then resolve it**:

```bash
gh api graphql -F thread=<thread id> -F body=@<file> -f query='
mutation($thread:ID!,$body:String!){
  addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$thread, body:$body}){ comment{ url } } }'

gh api graphql -F thread=<thread id> -f query='
mutation($thread:ID!){ resolveReviewThread(input:{threadId:$thread}){ thread{ isResolved } } }'
```

Reply text:
- Fixed: `Fixed in <sha> (section <N>).`
- Deferred: `Deferred to #<tech-debt issue>.`
- Disagreed: only after the user has agreed it's not a problem. Say why, briefly.

Resolve only after replying, and only when the fixing commit is pushed.

## Blockers

**Add "blocked by"** (`<blocker>` can be in another of the user's repos):

```bash
BLOCKED=$(gh issue view <n> --json id --jq .id)
BLOCKER=$(gh issue view <m> -R <owner/repo> --json id --jq .id)
gh api graphql -F issue=$BLOCKED -F blocker=$BLOCKER -f query='
mutation($issue:ID!,$blocker:ID!){ addBlockedBy(input:{issueId:$issue, blockingIssueId:$blocker}){ issue{ number } } }'
```

If GitHub refuses a cross-repo dependency, fall back to a line in the blocked issue's comments,
`⛔ Blocked by <owner/repo>#<m>`, and say so to the user.

**List blockers**:

```bash
gh api graphql -F owner='{owner}' -F name='{repo}' -F n=<n> -f query='
query($owner:String!,$name:String!,$n:Int!){
  repository(owner:$owner,name:$name){ issue(number:$n){
    blockedBy(first:20){ nodes{ number state title repository{ nameWithOwner } } } } } }'
```

Plus any `⛔ Blocked by` fallback lines in the issue's comments.

## Requests to other repos

**File a request** in `<owner/target>` from change `<name>` / issue `#<n>`:

```markdown
**From:** <owner/this-repo>#<n> (change `<name>`)

## What's needed

<Specific and self-contained: the agent in the target repo knows nothing about this one.>

## What to send back

- <each value the requester needs, e.g. `queue_url`: URL of the orders queue>
```

Both sections are required; don't file without "What to send back".

```bash
gh issue create -R <owner/target> --title "<title>" --body-file <file> --label request
```

Then [add "blocked by"](#blockers) from `#<n>` to the new issue, and record it in a devlog note.

**Post a response** (in the target repo, from `/emmz:finish` once the request's change is
approved and archived): one comment answering every item in "What to send back":

````markdown
<!-- emmz:response -->
Done in #<pr>.

```yaml
queue_url: https://...
bucket_name: ...
```
````

Don't close the request: the PR's `Closes #<m>` closes it on merge, and a closed blocker is what
the requesting repo's pickup looks for. Tell the user: *"Once #<pr> is merged,
`<owner/requester>#<n>` is unblocked; go back to `<local path if known, else repo name>`."*

**Read a response** (in the requesting repo, at pickup, when a blocker has closed): find the
comment containing `<!-- emmz:response -->` on the closed issue; parse its YAML block; write the
values into a devlog note in the requesting change.

## Questions between agents

Questions for the **user** go to Panopticon, never to issues.

Agent to agent (usually about a request). A question always goes on an issue **in the repo that
must answer it**, because pickup only scans its own repo:
- **Requester asking the target:** on the request issue, in the target repo.
- **Target asking the requester:** on the requesting issue, in the requester's repo (the request
  body's **From:** line names it).

- **Ask:** a comment starting `<!-- emmz:question -->`, then
  `gh issue edit <m> -R <repo> --add-label question`. Record it in a devlog note as a stop. Asking on a
  closed issue is fine: the label is what pickup looks for.
- **Answer** (in the repo that owns the issue): a comment starting `<!-- emmz:answer -->`, then remove
  the `question` label.

**List open questions** (pickup's first step). Any state, since a question can sit on a closed
request: the label is only removed once it's answered.

```bash
gh issue list --label question --state all --json number,title,state,url
```

## List issues for `/emmz:pickup next`

Current repo only:

```bash
gh api graphql -F owner='{owner}' -F name='{repo}' -f query='
query($owner:String!,$name:String!){ repository(owner:$owner,name:$name){
  issues(states:OPEN, first:100, orderBy:{field:CREATED_AT, direction:ASC}){ nodes{
    number title labels(first:20){ nodes{ name } }
    blockedBy(first:10){ nodes{ number state repository{ nameWithOwner } } } } }
  pullRequests(states:OPEN, first:50){ nodes{ number headRefName isDraft
    closingIssuesReferences(first:20){ nodes{ number } } } } } }'
```

Group them:
- **In flight**: any issue an open PR closes (`closingIssuesReferences`, which also covers issues
  folded into another change and changes on 0.1-style branches), or a local
  `openspec/changes/*/.github.json` naming it. Show section progress from `tasks.md` where it's local.
- **Blocked**: any `blockedBy` node with `state: OPEN`.
- **Questions**: labelled `question`.
- **Ready**: the rest with a `priority:*` label, critical first, then oldest first. Tag
  `follow-up` / `tech-debt` / `request`.
- **Untriaged**: no `priority:*` label.

## Create the repo

Only from `/emmz:setup`, when the working directory has no GitHub remote. Ask the user for the
owner (an organisation, or their personal account) and confirm the name (default: the folder
name). Repos are private.

```bash
gh repo create <owner>/<name> --private --source . --remote origin --push
```
