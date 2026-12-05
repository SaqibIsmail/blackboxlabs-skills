---
name: build
description: >
  Unified builder for one Jira ticket, or — given a Story key — every ticket under it in one
  batched run. Reads the shared context chain once per run, runs every spike ticket first, then
  every task/bug ticket: one continuous implementer subagent builds the whole batch back-to-back
  (resumed via SendMessage, self-QA between tasks), then one reviewer subagent reviews the whole
  batch at full per-task depth plus cross-task coherence, followed by one fix loop. Worktree,
  branch, ledger and loaded context carry across the Story. A single ticket key runs the same way,
  as a batch of one. Picks the implementer/reviewer briefs by the ticket's `scope` label
  (frontend/backend/shared). Supersedes build-frontend and build-backend.
argument-hint: '<ticket-key-or-story-key>'
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - Task
  - SendMessage
  - Skill
  - AskUserQuestion
  - EnterWorktree
  - ExitWorktree
  - mcp__graphify__list_repositories
  - mcp__graphify__graph_stats
  - mcp__graphify__graphify_rank_files
  - mcp__graphify__query_graph
  - mcp__graphify__graphify_find
  - mcp__graphify__graphify_callers
  - mcp__graphify__graphify_callees
  - mcp__graphify__graphify_file_neighbors
  - mcp__graphify__graphify_impact
  - mcp__graphify__impact_and_risk
  - mcp__graphify__graphify_tests_for
license: MIT
---

# /build

Picks up one Jira ticket — or, given a Story key, every ticket under it — and carries it through
to done. Reads the shared context chain once per run (Steps 1–9), the same consult every branch
below shares, then runs every `spike` ticket in the batch first (Branch A: dispatches the matching
research skill, independently verifies its findings, embeds them — nothing gets trusted
unverified), because a `task`/`bug` ticket may be blocked by one. Only once every spike in the
batch is done does Branch B start: `subagent-driven-development`'s engine — one worktree, one
ledger, one continuous implementer subagent (resumed per task via `SendMessage`, not re-spawned)
that builds the whole batch's task queue back-to-back with only its own self-QA between tasks, then
one reviewer subagent dispatched once, after the whole batch is built, over the whole batch's diff
at full per-task depth plus cross-task coherence, then one consolidated fix loop, then finish —
over the batch's whole task/bug set, forking only the implementer/reviewer's brief *content* by
each ticket's `scope` label (`frontend`/`backend`/`shared`), never the control flow itself.
Supersedes `build-frontend` and `build-backend` outright — neither stays in use, for any case.

**Why batching exists at all:** Steps 1–9 below — reading the ticket chain, the feature plan, doc
routing, mined baselines, coding-standards docs, this repo's own pattern reference — cost real
tokens to load. Run per ticket, that cost is paid once per ticket even when three sibling tickets
under the same Story share the same doc set, the same page, often the same files. Run once per
Story, it's paid once. The same logic applies one level down: a fresh implementer subagent
re-spawned per task re-pays whatever it needs to read to do the task; the same implementer,
resumed via `SendMessage` for the next task, already has it. Batching is that idea applied at both
levels — the orchestrating session's own context, and each dispatched subagent's.

## Cloud or Mac? Pick once, at the start

Run `echo "$CLAUDE_CODE_REMOTE"` once.

- **Empty → Mac / local session.** Everything below runs exactly as written: Jira by direct REST
  with `.env` auth, GitHub with `gh`.
- **`true` → Claude Code cloud session.** There is no `.env` and no Jira token. Every "direct REST +
  `.env` auth" step below uses the **Atlassian connector** instead, and the "not through an MCP
  tool" / "no MCP tool involved" lines below apply to the Mac only. `cloudId` is the host of
  `ticketing.jira_site_url`; if that is empty, call `getAccessibleAtlassianResources` once.

  | REST call in this skill | Atlassian connector |
  |---|---|
  | `GET .../issue/<key>` (Step 2) | `getJiraIssue` with `view: "evidence"` (type, status, labels, description, links) |
  | `GET .../search/jql?jql=parent=<key> ORDER BY key` (Step 2) | `searchJiraIssuesUsingJql`, same JQL, `view: "evidence"` |
  | `GET .../issue/<key>/transitions` (A6, B9) | `executeRead` with `name: "listJiraIssueTransitions"` |
  | `POST .../issue/<key>/transitions` (A6, B9) | `transitionJiraIssue` with that `transitionId` |
  | `POST .../issue/<key>/comment` (A6) | `addOrEditJiraIssueComment` (Markdown body) |

  GitHub in the cloud: don't use `gh` for PRs (cloud sessions allow it for search only). Push with `git push` as usual, open the
  B9 PR with the GitHub tool `create_pull_request`, and leave CI waiting to `resolve-pr-comments`.
  Graphify tools are usually missing in the cloud; the Graphify step already skips itself then.
- **`true`, but no Atlassian connector tools in your tool list** → stop and tell the user to
  connect the Atlassian connector in claude.ai. Never ask for a token in chat.

## Step 1 — Read `PROJECT.md`

Read the project-root stub, then `<vault_path>/<company-slug>/project.md` for the rest — stack,
`doc_map_source`, the `coding_standards` fallback list, and ticketing config. Same first move every
skill in this pipeline already makes.

## Step 2 — Read the target and detect its shape

Fetch the given key via a direct REST call — `GET https://<ticketing.jira_site_url>/rest/api/3/issue/<key>`,
HTTP Basic Auth with `<ticketing.jira_email>:$JIRA_API_TOKEN` (the token read from this project's
own `.env`, matching `ticketing.auth_env`; the email/site are non-secret and come straight from
`PROJECT.md`) — not through an MCP-based `jira-integration` tool. Never hardcode the token, echo
it, or let it appear in a logged command string; read it via shell env expansion only.

Check `issuetype`:

- **Story** → this is a **Story-batch run**. Also query `searchJiraIssuesUsingJql`-equivalent REST
  (`GET .../search/jql?jql=parent=<key> ORDER BY key`, which returns each child's `status` for free) for
  every child Subtask, and pull each one's `type`/`scope` labels, `status`, AC body, embedded `T0xx`
  task-ID list, and blocker links the same way.

  **Filter to `status: To Do` only — the batch touches nothing else.** A child ticket already `In
  Progress`, `In Review`, `Blocked`, or `Done` is excluded from the batch entirely: not re-built,
  not re-researched, not re-reviewed, not transitioned. It likely already has its own worktree,
  branch, or PR in flight from a separate run (solo or otherwise) — this batch has no business
  touching that state. This is a status check, not a merge/reconciliation problem: don't try to
  detect or reconcile another run's branch, just leave any non-`To Do` ticket alone entirely and
  report which ones were skipped and why, once, before Step 4 orders what's left. The one exception:
  a `To Do` ticket in the batch that's blocked by an excluded (already-`Done`) ticket still reads
  that blocker's embedded findings normally per Step 3 — reading a finished sibling's output isn't
  touching its ticket. A `To Do` ticket blocked by a non-`Done` excluded ticket (`In Progress`/`In
  Review`/`Blocked`) has no findings to read yet either — leave it out of this batch too, same as
  its blocker, rather than guessing at unfinished work.

  Everything from here on operates over **the batch** — the filtered `To Do` subset of the Story's
  children, not the Story's full child list.
- **Subtask / Task / Bug** → this is a **solo run**. The batch is that one ticket alone. Every step
  below still applies; a batch of one just means Step 4's ordering and the cross-ticket sharing in
  Steps 5–9 and Branch B are no-ops.

**Orca present and the batch has any task/bug ticket? Do B1's Orca path now, before Step 3.** The
new worktree's own chat runs everything from Step 1 onward, spikes included, so nothing below runs
in this chat unless B1 finds this chat already *is* the batch's build chat. A spike-only solo run
never needs a worktree (Branch A touches no git) and stays in this chat.

## Step 3 — Query `log-decision`, once for the batch

Call it in query mode with `{epic key, story key or null, ticket key}` — the Story's own key in a
batch run, or the lone ticket's in a solo run. This auto-walks ticket file → story
`scoping-calls.md` → epic `scoping-calls.md`/`scope.md` → company `scoping-calls.md` **once**;
every ticket in the batch shares the same epic/story ancestry, so this never repeats per ticket.
Existing entries are a resume, not something to re-derive.

**Missing notes are a stop, not an empty result.** Query the worktree's own copy of the vault (it
was cut from the target branch). If the epic's folder or a ticket's own file isn't there, the
epic's docs PR hasn't merged. Look for it (`gh pr list --search "<EPIC-KEY> in:title"`, or a
`docs/<EPIC-KEY>-*` branch on origin). If found, check out its vault folder into this worktree
(`git checkout origin/<docs-branch> -- <vault_path>/<company>/<EPIC-KEY>-<slug>`) so it ships with
this build's PR, and say so in the ledger and PR description. If found nowhere, ask Saqib before
building without the epic's notes.

Also resolve each ticket's own blocker, if it carries a "blocked by" link (per `senior-engineer`'s
blocker-link step) — a blocker is a sibling in the hierarchy, not an ancestor, so the walk-up above
never surfaces it on its own. **Check the blocking ticket's own embedded description first** —
once a spike passes A5 its write-up is embedded directly in the ticket it blocks (this pipeline's
"embed, don't just link" convention), and Step 2 already fetched that description in full. Only
fall back to reading the blocker's separate vault file when the ticket predates that embed. Extract
**two distinct named pieces**, not one — a caller two steps downstream (B4a, resumed hours later
via `SendMessage`, and B6, dispatched once after the batch is built) needs both without re-fetching
the blocker's ticket description itself:
- `reference_urls`: the `Reference source(s):` line (see `research-reference/SKILL.md` Step 7).
- `build_fidelity_checklist`: the full, literal text of the spike's `Build-fidelity checklist`
  section — every measured value and every named interactive mechanism, verbatim. This is the
  actual thing Branch B builds and reviews against (see B4a/B6 below) — `reference_urls` alone is
  not enough to carry forward, since the whole point of the checklist is that nobody downstream
  should need to go back to the live site to reconstruct it.

## Step 4 — Order the batch

Build the dependency graph from every ticket's blocker links across the batch. **A spike ticket
runs before anything it blocks** — this is why Step 10 runs every spike in the batch before Branch
B starts on anything. Among tickets with no spike blocking them, task/bug tickets keep
`senior-engineer`'s own planned sequence (already forward-dependency-free per that skill's Step
7). A solo run's batch is one ticket, so this step is a no-op there.

## Step 5 — Load the feature plan

Read `specs/<feature>/{spec.md,plan.md,tasks.md}` **once for the batch**, then isolate each
ticket's own `T0xx` subset from that same read. Prefer each ticket's own embedded task-ID list
from Step 2 when present; when it isn't, isolate the subset by matching that ticket's AC text
against `tasks.md` instead.

## Step 6 — Resolve documentation routing

Read `doc_map_source` (the target repo's own `AGENTS.md#Documentation map`), filtered to what the
**batch's** task subsets actually touch: the union of `scope` labels across every ticket in the
batch as the coarse filter, then file-path/keyword match per task. Never load every backend doc
for a batch that only touches one route.

## Step 7 — Load mined baselines, if any

Load `<vault_path>/<company-slug>/openspec/specs/<capability>/spec.md` and/or
`<vault_path>/<company-slug>/openspec/components/<component-name>/interface.md` for whichever
apply across the batch. Prefer each ticket's own embedded baseline link when present; when it
isn't, derive the path directly from the capability/component name named in `spec.md`.

## Step 8 — Load coding-standards docs

Load more `doc_map_source` rows if set; otherwise load `PROJECT.md`'s `coding_standards` fallback
list in full. Once for the batch.

## Step 9 — Load this repo's own pattern reference

Load, filtered by the union of `scope` labels across the batch:

- `frontend`/`shared` present anywhere in the batch → `skills/build/references/ecc-frontend-patterns.md`
- `backend`/`shared` present anywhere in the batch → `skills/build/references/ecc-backend-patterns.md`

This is a different source from Steps 6/8 — this repo's own pre-filtered generic patterns, not the
target repo's own docs. **These get handed to Branch B's implementer as a file path, not pasted
content** — see B4a.

## Step 9.5 — Code-graph pre-pass (only when Graphify is connected)

Optional, and skipped silently when it doesn't apply: run it only if the `graphify` MCP tools are
available in this session **and** `list_repositories` shows the target repo (matched by the
`owner/name` from `git remote get-url origin`) as `queryable: true`. Otherwise every step below
behaves exactly as if this step didn't exist — no prompt to install it, no error.

When it applies, once for the batch:

- **Record the graph's commit.** `graph_stats` returns the commit the index was built from — write
  it to the ledger as `graph_commit` (B2). Everything the graph says describes *that* commit, not
  the worktree. If it's behind the batch's base commit, note the gap; the graph is still useful for
  code that hasn't changed since.
- **Per ticket, map AC → code.** `graphify_rank_files` with the ticket's AC text, then
  `query_graph` with `skeleton: true` (signatures only — cheap) for the top hits. Keep the result
  as a short `graph_map` per ticket: the files and symbols this ticket most likely touches, as
  `path:line` pointers, not bodies.
- **Blast radius of what will change.** For the main symbols in each `graph_map`,
  `graphify_impact` (or `impact_and_risk` when the ticket touches shared/core code) — record the
  callers and dependents outside the ticket's own files as `graph_impact`. This is the list B6
  later checks the diff against.
- **Cross-ticket overlap.** Two tickets in the batch whose `graph_map`s name the same symbol are a
  coordination point — note it in Step 4's ordering (the earlier ticket's change is what the later
  one builds on), and flag it for B6's cross-task coherence check.
- **Linked tests.** `graphify_tests_for` on each `graph_map` symbol → `graph_tests` per ticket, the
  test files B4a's self-QA runs first.

All of it goes into the ledger as pointers (B2), never pasted into a dispatch. **Staleness rule,
everywhere below:** the graph never sees this batch's own edits. For any file the batch has already
changed, `Read`/`Grep` on the worktree wins over the graph; the graph stays authoritative only for
code the batch hasn't touched.

## Step 10 — Run every spike in the batch first

For each `spike`-type ticket in the batch, in Step 4's order, run Branch A to completion (through
A6, closing the ticket) before Step 11 starts. A solo run over a spike ticket runs Branch A alone
and stops there — Branch A never touches Branch B.

### Branch A — spike ticket (produces no code)

**A0 — Dispatch by research-kind label.** A spike ticket carries `research-mechanism` or
`research-ux` (assigned by `senior-engineer`) — dispatch `research-reference` for the former,
`research-ux` for the latter. A design-spike ticket (no idea existed yet at all) carries neither
and isn't a spike this branch handles the same way — it's a request for a human design decision,
not a research dispatch.

- **A1** — Dispatch the chosen skill (via `Skill`) with the reference/subject, "what it needs to
  become"/"why it matters" from the ticket, plus Steps 1–9's gathered context. `build` is
  `research-reference`'s documented caller and `research-ux`'s only caller. When Step 9.5 ran,
  also pass the spike's `graph_map` plus one `query_graph` answer to "how does this codebase
  already do <the thing being researched>?" — so the stack-mapping half names the existing
  component/file it should extend instead of proposing a new one blind.
- **A2** — Re-read the actual write-up wherever Step 6/7 of the dispatched skill put it (ticket
  description / its `log-decision` entry) as fresh input — its own "done" claim isn't the gate.
- **A3 — Verify (the real gate), adapted by which skill ran:**
  - **Structural completeness**: for `research-reference`, both halves present and non-placeholder
    — the real-mechanism write-up (library/DOM/keyframes/trigger) *and* the stack-mapping (the
    concrete file/component it becomes here) *and* a `Build-fidelity checklist` (its own required
    third part, per `research-reference/SKILL.md` Step 7) itemizing every measured value and every
    distinct interactive mechanism found — missing the checklist fails this check even if the prose
    above it is thorough, since the checklist (not the prose) is what B6's reviewer later checks
    the finished build against line-by-line. For `research-ux`, the near-mandatory/differentiator
    split *and* the recommended set for this specific ticket — a flat undifferentiated list fails
    this check regardless of how detailed it looks. Either skill: missing or "TBD" on its required
    half fails.
  - **Fidelity check**: for `research-reference`, re-read `PROJECT.md.stack` directly (don't trust
    its own check) and confirm every named library in the mapping is actually in it, unless
    explicitly flagged as a new-library decision resolved via `log-decision`. For `research-ux`,
    confirm every claimed near-mandatory field/action actually cites which comparable example(s)
    it came from — an uncited claim fails this check the same way an unverified stack claim would.
  - **Concreteness ("no guessing") test**: for `research-reference`, every claimed behavior needs
    an exact target file plus real values — hex/rgb, px/ms, easing curve, prop/selector names. For
    `research-ux`, every recommended field/action needs to be a specific, nameable thing ("year,
    make, model, mileage, price, one photo, a 'View details' CTA"), not a category ("relevant
    vehicle info"). Grep for hedge language ("something like," "TBD," "roughly," "relevant," "as
    needed") on either skill's output — a hit with no attached specific value/name fails that item.
  - **Zero-memory implementability**: read the write-up as a session that never ran the research —
    could it write the first line of code (or the first line of a component's markup) from the
    text alone? Any unanswered "which file / which existing component / which exact prop / which
    exact field" question restates a concreteness failure as the actual acceptance test.
- **A4 — On failure**: don't embed anything. Either send `research-reference` back with the
  specific named gap (cap 2 corrective rounds), or — if the gap is a genuine open stack decision —
  stop and ask via `AskUserQuestion` rather than resolve it silently.
- **A5 — On pass**: embed the verified write-up (both halves, plus the `Build-fidelity checklist`
  for `research-reference`) directly in the ticket description (embed, never just link — this
  pipeline's standing convention). Append a short "verified `<date>` by `build` — passes
  structural/stack-fidelity/concreteness gate" entry to the ticket's own vault file via
  `log-decision` (write mode, `level: ticket`) — not a raw file edit, so the same
  graph-connectivity maintenance (parent link + children table) that every other vault write gets
  still applies here.
- **A6 — Close the ticket**: `GET .../issue/<key>/transitions` to find the right transition ID,
  then `POST .../issue/<key>/transitions` with it, and `POST .../issue/<key>/comment` noting that
  the dependent build ticket can proceed with the mapping now embedded and verified — same direct
  REST + `.env` auth as Step 2, no MCP tool involved.

Branch A never touches git — no worktree, no implementer dispatch, no PR.

## Step 11 — Run every task/bug ticket in the batch

Everything below runs **once**, over the batch's whole task/bug set in Step 4's order — it is not
re-entered per ticket the way Branch A is per spike. A solo run's batch is one ticket, so this is
just that ticket's own task subset.

### Branch B — task/bug tickets (`subagent-driven-development` wraps the whole batch)

**Autonomy contract** (stated once, applies throughout): rulings-not-stalls. Only four things stop
this branch for the user: an irreversible/destructive op, a security-sensitive action, a side
effect outside the worktree (push/merge/publish to shared state), or a plan so broken every path
forward is a guess. Everything else is a judgment call, logged as `Ruling: <what> — <why> — <cost
if wrong>`. One standing gate sits outside that list: B3.5's mockup approval, which holds UI tasks
only (backend work carries on). It is never waived by a Ruling.

- **B1 — Worktree setup, once for the whole batch.** Two paths, picked by whether Orca is here:
  `command -v orca` succeeds (or `ORCA_*` env vars are set). A cloud session never has it.

  **Orca present → the batch gets its own Orca worktree, with its Jira ticket linked and its own
  Claude chat running the pipeline.** Saqib's standing rule (2026-12-04): on SCRUM-435, B1 made the
  worktree with raw `git worktree add` and ran everything as subagents of the chat that called
  `/build`, so the worktree had no Jira link and no chat of its own to follow from Orca's sidebar.
  Because the new chat runs the *whole* pipeline, this path runs right after Step 2 (see there),
  not here in sequence. Every flag below is checked against `orca worktree create --help`,
  `orca agent launch --help` and `orca reference add --help`; check them again before adding any.
  1. **Already in this batch's worktree?** (`using-git-worktrees` Step 0 says linked worktree, and
     the current branch carries the batch key.) Then this chat *is* the build chat: go on to Step 3.
     If `orca worktree current --json` shows no Jira link on it, add one (as in 2).
  2. **The batch already has a worktree elsewhere?** (`git worktree list` shows a branch carrying
     the batch key, or `orca reference find <KEY> --json` returns a workspace.) Don't make a second
     one. Link the ticket if it isn't: `orca reference add <Jira browse URL> --worktree
     path:<path> --json`. Start a chat there if none is running it: `orca agent launch --agent
     claude --worktree path:<path> --prompt '<prompt below>' --json`. If Orca doesn't list it
     (made with raw git), run `orca repo set --repo path:<repo root> --external-worktree-visibility
     show --json` first.
  3. **Otherwise create it.** If `orca repo show --repo path:<repo root> --json` fails, register
     the repo first: `orca repo add --path <repo root> --json`. Then:
     ```
     orca worktree create --repo path:<repo root> --name <short-name> \
       --branch <type>/<KEY>-<verb>-<what> --base-branch <base> --no-parent \
       --reference <Jira browse URL> \
       --agent claude --prompt '<prompt below>' --json
     ```
     - `<repo root>`: the main checkout, `dirname "$(git rev-parse --path-format=absolute
       --git-common-dir)"`.
     - `<KEY>`: the Story key for a batch run, the lone ticket's key for a solo run. `<type>` is
       `fix` for a bug, `feat` otherwise (the repo's own branch naming rule wins if it differs).
       `<short-name>`: lowercase key plus one word, e.g. `scrum-435-carfax`.
     - `<base>`: the target branch every docs PR merged into (e.g. `origin/dev`, fetched first).
       Nothing on record → the repo's Orca base ref (`orca repo show` → `worktreeBaseRef`).
     - `<Jira browse URL>`: `https://<ticketing.jira_site_url>/browse/<KEY>`.
     - `--no-parent`: a build is top-level work, not a child of the chat that launched it. Don't
       pass `--setup`; the repo's own setup policy (install, copy `.env`) applies.
     - `<prompt below>`: `/build <KEY>`, then: "You are the build chat for <KEY>, in its own Orca
       worktree on <branch> (base <base>), made by /build in another chat. B1 is done here: do not
       create another worktree. Run the whole pipeline in this worktree from Step 1; if
       .build/<KEY>/progress.md exists, resume from it per B2." Keep it free of apostrophes so
       the single quotes around it hold.
  4. **Then the originating chat stops.** Confirm the launch from the JSON (`result.launch`:
     `prompt.outcome` is `journaled` or `handed-to-terminal`), report the worktree id and path, the
     branch, the agent handle and the Jira link to Saqib, and end the run: no Step 3 onward, no
     subagents, no ledger here. If the reply was lost, re-issue the same command with the
     `--retry-launch <operationId>` from the error — never a fresh create.

  **No Orca → unchanged.** Per `using-git-worktrees`: detect existing isolation first
  (`GIT_DIR`/`GIT_COMMON`); if none, use this harness's own native worktree tool
  (`EnterWorktree`/`ExitWorktree`) rather than raw `git worktree add`, and the run carries on in
  this chat.

  **Consent:** get it before creating a worktree if no preference is already on record. With Orca
  present, Saqib's standing rule above *is* the preference on record, so don't ask. Without Orca,
  ask as before. **One worktree, one branch, for the entire batch** — every child ticket's tasks
  commit to the same branch, so a Story-batch run produces exactly one PR at B9, not one per ticket
  (a solo run's branch still covers just its one ticket, same as before).
- **B2 — Ledger init, check for a resume first.** The ledger lives at the *committed* path
  `.build/<story-key-or-ticket-key>/progress.md`, not worktree-scratch — check whether it already
  exists before creating it. If it does (a prior session was interrupted, or this batch is being
  picked back up), read it and resume at the first task without a `complete` line — don't
  re-dispatch tasks the ledger already shows done. Only on a genuine first run: seed it fresh with
  the batch's identity (Story key, or the lone ticket key), the Step 5 task subsets **across every
  ticket in the batch, in Step 4's order, each entry tagged with its own ticket key**, the scope
  label(s), and *pointers* to Steps 1–9's gathered context (not copies) — so a resumed session
  reconstructs context from the ledger alone. The epic's `scope.md` entry (from Step 3's walk-up)
  gets its own named pointer — `epic_goal_ref: <path to the epic's scope.md>` — not folded
  anonymously into a generic context bucket, since B3.5 needs to cite it specifically. **Each
  ticket's own `reference_urls: <url1>, <url2>, ...` and `build_fidelity_checklist: <verbatim
  text>`** get the same named-pointer treatment when Step 3 extracted them — omit both fields
  entirely for a ticket with no such provenance, rather than writing them empty; B4a and B6 both
  key off `reference_urls`' presence per-task to decide whether a visual-comparison pass applies to
  that task, and read `build_fidelity_checklist` directly from the ledger rather than re-fetching
  the blocking ticket's description each time they're resumed. When Step 9.5 ran, the ledger also
  carries `graph_commit` once for the batch and, per ticket, `graph_map`, `graph_impact`, and
  `graph_tests` — pointers only, omitted entirely when Step 9.5 didn't run.

  **A resume is for picking up an interrupted batch, not for patching around a process change
  mid-flight.** If `build`'s own steps changed (a `SKILL.md` edit) after this batch's B4 loop
  already ran once, that is not a resume — re-dispatch a fresh B4a implementer for the affected
  task(s) through the *updated* steps, and re-run B6's review over the resulting diff, rather than
  the orchestrating session patching the result by hand outside the loop.
- **B3 — Model tiering**, recorded per task in the ledger before dispatching — never inherited
  silently from the session default. Choose per task, not off a fixed table: boilerplate/simple
  CRUD work → the cheapest tier; typical feature logic → the standard tier; security-sensitive,
  tricky, or already-escalated work → the most-capable tier. Treat this as a judgment call to
  refine against real tickets, not a fixed lookup table.
- **B3.5 — Frontend surface framing, once per batch, not per ticket (frontend/shared scope only).**
  A Story in this pipeline already corresponds to one page/surface (its sibling tickets are that
  page's sections), so this now runs once at the start of the batch's Branch B phase, directly —
  no per-ticket cache round-trip needed within a single run.
  - **Always run, never skipped as a Ruling** (Saqib's standing rule, 2026-12-04). Every step
    below runs for any batch with a `frontend`/`shared` ticket, even when a ticket says "follow
    existing patterns": the existing patterns are input to `shape` and the design read, not a
    reason to skip them.
  - Run `impeccable context` once, at the start of this step. It loads whatever `PRODUCT.md`/
    `DESIGN.md`/surface-brief state already exists and returns directives saying what's missing or
    stale — this is the self-check already built into `impeccable` itself; `build` doesn't
    hand-roll an existence or hash check of its own. Follow those directives as-is: if it says
    `PRODUCT.md` is missing, that directive triggers `init` (one-time interview for
    audience/purpose/voice); if it flags `DESIGN.md` missing/stale against the real theme/code,
    that triggers `document` (regenerates it from what's actually built). Neither runs unless
    `context` itself says to. When either does fire, hand over extra context in the same dispatch
    rather than letting them start from a blank interview/scan: `init` gets `vision.md`'s content
    alongside it; `document` gets `project.md`'s `stack:` list alongside its normal codebase scan.
  - `shape` (the surface brief) + `design-taste-frontend`'s **design read** (page kind, vibe words,
    audience, brand assets, quiet constraints), **both grounded in the epic's own `scope.md`**
    (the real goal), not just the batch's narrow ticket text. Already fetched by Step 3's
    `log-decision` walk-up — cite it explicitly here, tagged: `Epic goal (from epic_goal_ref):
    <content>`, kept distinct from any one ticket's own AC and from `PROJECT.md`'s stack.
    Its three dials (VARIANCE/MOTION/DENSITY) are scoped to the **page/surface** — since that's now
    exactly what a Story-batch run *is*, this runs for real exactly once per batch and every task
    in Branch B below shares the same dial-set, with nothing left to redecide. (A solo run over one
    ticket that turns out to share a page with tickets outside this batch still checks
    `log-decision` at the Story level first, the same way, in case a sibling ticket outside this
    run already logged it.) The result is written to the Story's `scoping-calls.md` via
    `log-decision` (write) either way, so a *later, separate* run touching the same page can reuse
    it.
  - **No cap on `overdrive`** — a per-task judgment call, not a tracked, capped resource.
    `impeccable`'s own docs support a `[target]`-scoped `overdrive` per component/section, so a
    page can have more than one flourish moment if a task calls for it.
  - **Mandatory contrast check, any time `init`/`document`/`extract` above actually creates or
    changes `DESIGN.md` or `.impeccable/design.json`.** For every text/background color pairing
    declared in `DESIGN.md`'s `components` frontmatter (and the sidecar's matching CSS), compute
    the real WCAG 2.1 relative-luminance contrast ratio — normal text needs ≥4.5:1, large text
    (≥24px, or ≥19px bold) and UI components/graphical objects need ≥3:1. A failing pairing is
    never shipped as-is: replace it with a token the project **already declares** — `DESIGN.md`'s
    own `colors:` block or `docs/design-system.md`/the project's real CSS custom properties — never
    an invented value. Log the swap via `log-decision` citing both numbers. This does not replace
    B6's independent check below — a pairing can pass here and still get broken by how an
    implementer actually wires it up.
  - **Mockup approval before any UI is built** (same standing rule). Render each UI mockup — one
    per surface/section the batch builds, from the surface brief above, in the project's own
    design system — as an HTML file at `specs/<feature>/mockups/<KEY>-<surface>.html`, so the
    approved version ships with the PR. Open it for Saqib with `npx -y lavish-axi <file>`, then
    wait for feedback with `npx -y lavish-axi poll <file>`. Call the CLI directly: the `lavish`
    skill may not be installed in a fresh worktree (`npx -y lavish-axi --help` and `npx -y
    lavish-axi design` give current guidance). Run the poll as a tracked background job (Bash
    `run_in_background`, which wakes this chat when it returns), never `&` or `nohup`. Feedback →
    revise the file and poll again; only an explicit approval unlocks UI work.
    - **Backend may proceed meanwhile.** B4 works the queue's `backend` tasks, and the backend
      half of `shared` tasks, first. No `frontend` task, and no frontend half of a `shared` task,
      starts until Saqib approves its mockup.
    - Record each approval (file path, date) in the ledger and via `log-decision` in the Story's
      `scoping-calls.md`. B4a's frontend brief gets the approved mockup's path; B6 checks the
      built UI against it.
    - After approval the pipeline runs end to end: no further stop beyond the autonomy contract's.
  - `polish` (final alignment pass) is deferred to B6, not repeated per task.
  - **`extract`** doesn't belong here at all — it's a periodic, non-blocking suggestion at B9 once
    several tickets have landed.
- **B4 — One continuous implementer, resumed task-to-task, not re-spawned, builds the whole
  batch's task queue back-to-back. No independent review happens inside this loop** — every task
  gets only its own self-QA before the implementer moves on to the next one. The whole batch is
  built before B6 dispatches any independent review:

  - **B4a) Spawn ONE implementer subagent for the whole batch, once, before the task loop
    starts** (via `Task`). Its opening brief carries what used to be re-pasted into every
    per-task dispatch — now as **file paths, not inlined content**, since the implementer already
    has `Read`/`Grep` and can pull exactly the slice a given task needs instead of absorbing the
    whole file up front:
    - `frontend` → the path to Step 9's `ecc-frontend-patterns.md`, `design-taste-frontend`'s own
      anti-slop rules doc, `impeccable`'s Commands table + `routing.md`, and B3.5's surface brief
      (design read + dial-set — this one is small enough to pass directly, it's the *output* of a
      dedicated step, not a doc to re-read), plus the path of each mockup Saqib approved at B3.5.
    - `backend` → the path to Step 9's `ecc-backend-patterns.md`, `postgres-patterns`/
      `database-migrations`, `api-design`, `test-driven-development.md` (the real Iron Law,
      Red-Green-Refactor cycle, and Common Rationalizations table — vendored in full, not
      paraphrased) and `verification-before-completion.md` (the real Iron Law and Gate Function for
      "no completion claims without fresh evidence"), plus the `AC-<N>` criterion-ID bridge (this
      project's own convention, not part of either vendored file).
    - `shared` → both.
    - **When Step 9.5 ran**: the ledger path for the `graph_*` fields, `graph_commit`, the
      staleness rule (worktree beats graph for any file this batch already changed), and how to use
      the graph instead of broad grepping: start each task from its `graph_map`; before changing a
      function's signature or behavior, `graphify_callers` on it so every caller gets updated in
      the same task; `graphify_find`/`query_graph` to locate an existing helper before writing a
      new one; and in self-QA, run that task's `graph_tests` first, before the rest of its
      affected tests.
    - The batch's ordered task queue (ticket key + task ID + AC per entry), and instruction to
      work it in order: **finish one task's self-QA — `critique`+`audit` (`impeccable`'s commands)
      for a `frontend` task; `test-driven-development.md` + `verification-before-completion.md`
      above (Red-Green-Refactor, watch-it-fail, delete-means-delete, no completion claims without
      fresh evidence) plus the `AC-<N>` tag and the reality check below for a `backend` task; both
      halves for `shared` — non-negotiable either way**, report done, then move straight to
      the next task — no independent review happens between tasks, and the implementer does not
      wait for one. Its own context (everything it already read, every decision it already made
      this batch) carries forward task-to-task the same way it always did; what changed is that
      nothing external interrupts the queue until every task in it is built.

    Then, for each task in Step 4's order: `SendMessage` the same implementer (not a fresh `Task`
    — it's already alive) with just that task's own AC, ticket key, and, when set,
    `build_fidelity_checklist` in full, verbatim — it's small, and it must be checked line-by-line,
    not summarized.

    **Build strictly from the checklist. Do not browse `reference_urls` by default.** This
    reverses an earlier version of this step (live-tested against a real ticket): the checklist
    exists precisely so nobody downstream has to re-derive it, and a real run showed the
    implementer re-browsing the reference site found nothing the checklist didn't already have —
    same interactions, same coordinates, no new measurement, at real token cost (a full live-site
    sweep runs tens of thousands of tokens in screenshots alone). If a checklist line is genuinely
    ambiguous or contradictory once you're actually building against it — not "I'd feel more
    confident checking," a specific, nameable gap — that's a **Research-gap exception** (see B7):
    stop and let the orchestrator dispatch `research-reference` back for that one narrow question,
    rather than opening a browser yourself. If the implementer judges a checklist line doesn't fit
    this task at all, it logs a Ruling naming exactly which line and why, and flags it in its own
    done-report — never a silent simplification either way.

    For a `backend` task, the reality check that used to run "per task, never cached" (reading the
    real Flyway migrations, grepping real route handlers for reuse-vs-new) still runs **per task**
    even inside this persistent session — schema/routes genuinely can change task to task within
    the same batch, so this specific check is never skipped, only everything *around* it (the
    static pattern docs) stops being re-read.

    For a `shared` task: backend half first, always — frontend's task then imports the real shared
    type backend's TDD work just created, rather than guessing at a shape.

  - **B4b) Ledger update, per task**: task id, ticket key, model used, self-QA result (pass/fail +
    what the task's self-QA — `critique`/`audit` for frontend, TDD discipline + reality check for
    backend — found and fixed). No reviewer verdict yet — no independent review has
    happened at this point in the batch; that's B6's job, once, after every task above is built.
- **B5** — repeat B4's per-task build-and-self-QA cycle for every remaining task in the batch's
  ordered queue, driven by the orchestrating session, using the same persistent implementer
  throughout — no re-spawn between tasks on the happy path, and no review dispatched between them
  either.
- **B6 — One reviewer subagent, dispatched once, after every task in the batch is built.** This
  single pass now carries the full depth an earlier per-task reviewer used to apply separately to
  each task, plus the cross-task/whole-branch checks that only make sense once everything exists
  together — merged into one dispatch instead of split across N+1 review rounds:

  - Spawn it via `Task`, most-capable model, with its own opening brief as file-path pointers
    (doc-map rows, coding-standards docs, `database-reviewer`'s checklist for DB-touching tasks)
    rather than pasted content.
  - **For every task in the batch, in order**, check:
    - the ticket's own AC (Given/When/Then) and `T0xx` task text against that task's real diff;
    - for backend: confirm the criterion-ID tag exists and the test genuinely failed then passed —
      re-run it, don't take the implementer's word for it;
    - **caller/impact coverage, when Step 9.5 ran**: for every symbol whose signature or behavior
      the task's diff changed, `graphify_callers` (and the ticket's `graph_impact`) lists who
      depends on it — any caller outside the diff that should have changed and didn't is a
      blocking finding. Callers are taken from the graph only for files the batch didn't touch;
      for files it did, confirm with `Grep` on the worktree. `graphify_tests_for` on the same
      symbols confirms the changed behavior has a linked test;
    - **contrast check, mandatory for every `frontend`/`shared` task, unconditional** (does not
      require `reference_urls`) — grep the built component's real classNames/inline styles for the
      actual token pairs used, compute WCAG 2.1 contrast against the live-rendered result (start
      or reuse the dev server, screenshot or read computed styles) — a source-only read isn't
      enough, since a correct token declaration can still get overridden or dropped by the real
      build;
    - **visual comparison, when that task's `build_fidelity_checklist` is set**: check the real
      built result against the checklist, line by line — screenshot the built component at true
      resolution first, DOM/computed-style queries only to confirm a number the screenshot already
      flagged, never as a substitute for looking. **Do not browse `reference_urls` by default** —
      same reasoning as B4a: the checklist is the distilled, already-verified record of what the
      reference does, and re-browsing it to check a checklist that was itself built from browsing
      it is circular spend, not independent verification. The reviewer's actual independence comes
      from checking the *built* component fresh, not from re-visiting the source a second (or
      third) time. A checklist line the implementer flagged as a deliberately skipped Ruling is
      recorded here as a known, disclosed gap, not silently passed. If the built result and the
      checklist seem to genuinely disagree in a way that isn't resolvable by re-reading either one
      — not routine due diligence — that's a Research-gap exception (see B7): flag it rather than
      opening a browser to adjudicate it yourself.
  - **Then, once over the whole batch**: full test suite plus standards-score run fresh (not the
    per-task subset any earlier design would have scoped this to — there is no earlier per-task
    pass left to have already covered it), and cross-task coherence — the same file/pattern
    reintroduced across tickets, duplicated constants that should be shared, anything only visible
    with every task's diff in view at once. When Step 9.5 ran, start from its cross-ticket overlap
    list — those shared symbols are where two tickets' changes most likely collide — and use
    `graphify_find` on any new helper the batch added to check an equivalent didn't already exist.
  - **Output: one consolidated findings list**, each finding tagged with the task/ticket it belongs
    to and marked blocking or non-blocking, not a separate verdict per task.

  Because this whole pass runs once, in a single dispatch, it doesn't carry the "N prior review
  reports already sitting in this reviewer's own context by the time it reaches task N" cost or the
  matching anchoring-toward-its-own-earlier-verdicts risk an interleaved persistent per-task
  reviewer would have. The trade-off moves elsewhere instead: **a defect in an early task isn't
  caught until the whole batch is built**, so if a later task copies or builds on top of it, the fix
  may have to touch more files than if it had been caught right after the task that introduced it.
  For a `shared` ticket specifically — frontend's task already builds against backend's real output
  within B4a (backend half first, always) — a wrong backend shape means every frontend task built
  against it this batch is wrong too, not just flagged once. This is a known, disclosed trade-off of
  batching review to the end, not a solved one; if it proves costly in practice for `shared`-heavy
  batches, the fix is a narrow mid-batch checkpoint after backend's half of a `shared` task
  specifically, not reverting the whole design.
- **B7 — One fix loop over B6's consolidated findings list, max 5 rounds:**
  - **Rounds 1–3**: `SendMessage` the *same* implementer with the full findings list from B6,
    grouped by task — it's already alive with the whole batch's context loaded, so this is a plain
    continuation, not a reload. The implementer fixes everything outstanding across every flagged
    task in the round, not one finding at a time.
  - **Rounds 4–5**: this harness fixes an agent's model tier at spawn time — there's no way to bump
    an already-running agent to a more-capable tier, only spawn a new one with a `model` override. A
    fresh spawn is unavoidable here, but it doesn't need Steps 1–9's full context again: hand the
    new higher-tier agent a **compact escalation package** — B6's specific failure findings still
    outstanding after rounds 1–3, each flagged task's own AC/checklist, and the same file pointers
    B4a already used — not the original doc bundle. Once the remaining findings resolve (or round-5
    exhaustion → escalate to the user via `AskUserQuestion`, logged as a Ruling), this escalated
    agent is discarded.
  - **Re-verification**: after each round's fixes, B6's reviewer (same subagent, resumed) re-checks
    only what that round touched — not a full re-run of every check across the whole batch again.
  - **Research-gap exception**: if a finding traces back to a ticket's *embedded research findings
    themselves* being wrong or incomplete in practice — not an implementer mistake — don't resume
    the implementer to guess again with no new information. Dispatch whichever research skill
    produced the original findings once more, scoped narrowly to just that gap, re-run A3's
    verification on the correction, update the ticket's embedded findings, then resume the
    implementer with the correction. Counts as one fix round, same cap. Only applies to a ticket
    with real research provenance behind it (Branch A ran for it earlier).
  - **A visual-comparison failure is not a separate mechanism** — same 5-round cap, same round-5
    escalation. The one exception: if the mismatch traces back to the research write-up itself
    being too thin to build from, treat it as a Research-gap exception instead.
  - **Ledger update**: per finding, which task it belonged to, round count, final verdict.
- **B8 — Log non-obvious deviations** to `log-decision` — whenever a non-obvious scoping or
  implementation call was actually made during the build that isn't already captured elsewhere.
  Naturally Story-scoped for a batch run.
- **B9 — Finish.** Verify tests are green, then **always push the branch and open a PR** — no
  menu, no waiting on the user's choice (this supersedes `finishing-a-development-branch`'s
  merge/push/keep menu; its test-green gate still applies, and if tests aren't green, fix first
  rather than opening a red PR). **One PR for the whole batch** — its description lists every child
  ticket key it resolves. Update the ledger with the outcome. **Before pushing, write one dated
  `log-decision` entry per ticket in the batch — mandatory, not only for deviations:** Context =
  the branch and ledger path; Decision = what was built and every call made during the build
  (Saqib's rulings, renamed events, migration numbers, what was refused or deferred);
  Consequences = follow-ups and what wasn't verified. For a batch run, also one entry in the
  Story's (or, with no Story, the epic's) `scoping-calls.md` for cross-ticket calls. A ticket the
  batch picked up mid-build with no vault file yet gets one created the same way. **Commit every
  vault path `log-decision` returned in the build branch**, so the notes ride in this PR; after the
  PR opens, add its number to each entry in one follow-up commit. **Orca present:** link the PR to
  the batch's worktree as soon as it opens, `orca reference add <PR URL> --worktree path:<worktree
  path> --json`, so the sidebar shows ticket and PR together. Transition **every** ticket in the batch to "In
  Review" via the same direct REST + `.env` auth as Step 2/A6, looped over the set. **Frontend/shared
  batches only:** after several tickets have landed for this project, suggest (never force) running
  `impeccable extract` to consolidate repeated built patterns into `DESIGN.md`.
- **B10 — Hand off to `/resolve-pr-comments`, immediately after B9 opens the PR.** `standards-ci.yml`
  (`Standards Review`) and Greptile (`Greptile Review`, 5/5 confidence required) are required
  branch-protection checks on the opened PR — real gates `build` doesn't own or run itself, per the
  target repo's own `docs/hosting.md`. Don't wait on them, don't poll them, and don't fix their
  findings here: invoke the `resolve-pr-comments` skill via the Skill tool, passing the PR
  URL/number, the branch name, the worktree path, and the batch's ticket keys. That skill owns the
  whole loop from here (read findings → fix or dispute with fresh agents → re-trigger → repeat
  until all CI is green → message the user to merge). `build`'s own run ends once that skill
  returns its final report.

## Explicit defaults (chosen absent further user input — revisit if wrong)

- **A Story key triggers a batch run; a Subtask/Task/Bug key triggers a solo run over a batch of
  one** — same steps either way, since every step is written in terms of "the batch." Detected
  from the fetched issue's own `issuetype` at Step 2, never guessed from the key's shape.
- **A Story-batch run only ever touches `status: To Do` children.** `In Progress`, `In Review`,
  `Blocked`, and `Done` tickets are excluded outright, no exceptions — they may have their own
  worktree/branch/PR already in flight from an earlier solo or batch run, and this run has no way
  to know what state that work is actually in. This is a plain status filter, not an attempt to
  detect, merge, or reconcile another run's branch — simpler and safer than trying to be clever
  about partial state. A `Done` blocker's embedded findings are still read normally (reading a
  finished sibling's output isn't touching its ticket); a non-`Done` excluded blocker's dependent
  `To Do` ticket is excluded too, since there's nothing finished yet to read.
- **One worktree, one branch, one PR per batch** — a Story-batch run's every child ticket commits
  to the same branch and ships as one PR; a solo run's branch still covers just its one ticket.
  With Orca present, that one worktree is an Orca worktree with the batch key's Jira ticket linked
  and its own Claude chat running the whole pipeline (B1); the chat that called `/build` only
  creates it and reports back. Without Orca (cloud sessions), it's the native worktree tool or the
  `git worktree add` fallback, run from the calling chat as before.
  Chosen because the same context-reuse argument for the implementer/reviewer applies to review
  overhead too — reviewing one coherent Story-sized PR beats reviewing N small ones that all touch
  the same page.
- **One continuous implementer per batch, resumed via `SendMessage` task-to-task, not re-spawned
  per task; one reviewer, dispatched once after the whole batch is built, not resumed per task at
  all.** This is the main lever against context bloat: Steps 1–9's context, plus whatever static
  docs each subagent reads on its own, get paid once per batch instead of once per task, and the
  reviewer never accumulates N prior review rounds' worth of its own history before reaching the
  last task — it sees every task exactly once, fresh, in one pass. The earlier design (reviewer
  resumed per task, interleaved with the implementer) had a documented trade-off where persistence
  risked anchoring toward its own prior verdicts on a long batch; that risk doesn't apply to a
  single-dispatch reviewer. The trade-off that replaces it — an early defect not caught until the
  whole batch is built — is recorded at B6.
- **Pointers over pasted content, everywhere except the Build-fidelity checklist.** Every doc that
  used to get read by the orchestrator and re-pasted into a subagent's dispatch prompt (pattern
  references, standards docs, doc-map rows, `impeccable` routing) is now handed over as a file
  path; the subagent reads or greps only what a given task actually needs. The Build-fidelity
  checklist stays embedded verbatim in every per-task message — it's small, and it must be checked
  line by line, not summarized or re-derived from a path.
- **Live-browsing `reference_urls` happens exactly once per reference, inside Branch A's research
  dispatch — never again in Branch B.** Earlier versions of this skill had `research-reference`
  browse live *and* B4a's implementer browse live *and* the reviewer browse live — three full
  passes over the same site for one ticket. A real batch run (SCRUM-11, 2026-09-20) showed why this
  was pure waste: the implementer's live re-browse hit the same clicks at the same coordinates as
  the original research pass and surfaced nothing the checklist didn't already have, and a later
  task in the same batch never even opened the reference site despite being allowed to — it built
  entirely from the checklist. Each full live-site sweep runs tens of thousands of tokens in
  screenshots alone; three per ticket was the single largest cost driver in that run, well ahead of
  the per-task re-dispatch problem the rest of this batching redesign targets. The fix: `A1`'s
  research dispatch is the only place a browser opens for the reference site. B4a builds and B6
  reviews strictly against `build_fidelity_checklist`. The **Research-gap exception** (B7) is the
  one sanctioned way back to the live site — a specific, named gap the checklist can't answer,
  never a routine "let me double-check."
- **Tier escalation (B7 rounds 4–5) requires a fresh agent spawn — this harness has no
  running-agent model-tier upgrade** — but the fresh spawn gets a compact escalation package
  (specific failure + AC/checklist + pointers), not a full Steps 1–9 reload, and is discarded after
  its findings resolve; the batch's original implementer resumes afterward.
- Self-QA runs at two tiers, not one flat check: B4a's own per-task subset (lint, typecheck, this
  task's own affected tests, plus `critique`/`audit` for frontend or the TDD discipline + reality
  check for backend) against the resolved standards docs, and B6's full suite plus standards-score
  across the whole batch's diff, run once after every task is built. Standards-CI/Greptile remain a
  third, later gate on the opened PR — B10 hands it to `resolve-pr-comments`, which owns it.
- Every backend test file/block is tagged `AC-<N>: <criterion text>` against `spec.md`'s real
  criteria — an implemented AC with no matching tag fails review, and a tag citing a nonexistent
  AC fails it too.
- Visual comparison against a `research-reference`-sourced reference lives inside B6's single
  reviewer pass (one subagent judges code/spec compliance and visual similarity together, for every
  task in the batch), not a separate dedicated subagent — and a real mismatch is blocking, following
  B7's 5-round fix loop. `research-reference` (Branch A) is the only place that visits the live
  reference site; B4a and B6 both work from `build_fidelity_checklist` alone and do not re-visit it,
  per the live-browsing bullet above.
- The visual comparison is graded against `research-reference`'s own `Build-fidelity checklist`
  item by item, not a holistic "looks about right" impression — and it's a screenshot-first check.
  A checklist item the implementer explicitly chose to skip is recorded as a disclosed gap, not
  silently waved through.
- A `SKILL.md` process change mid-batch is not something an interrupted-session resume (B2) covers
  — re-run the affected task(s) through a fresh B4a implementer send under the *updated* steps, then
  re-run B6's review over the resulting diff, rather than the orchestrating session hand-patching
  the result outside the loop.
- Backend resilience/perf choices are either already required by the AC, or logged as an
  architectural call via `log-decision` — no mandatory ritual gate on every task beyond the one
  conditional retry/cache/backoff prompt carried in the backend brief.
- Backend tasks have no B3.5-equivalent per-page framing step — backend consistency comes from the
  coding-standards and doc-map context already loaded at Steps 6/8, not something inferred fresh
  per ticket.
- The ledger is committed at `.build/<story-key-or-ticket-key>/progress.md`, not worktree-scratch,
  and stays in git history after merge — no cleanup step. Everything else in the workspace
  (briefs, review packages, reports) stays worktree-local scratch. Re-invoking `build` on a batch
  whose ledger already exists is a resume, not a fresh run — pick up at the first task with no
  `complete` line rather than re-dispatching finished tasks.
- Model tier is chosen per task, not read off a fixed table — boilerplate/CRUD work → the cheapest
  tier, typical feature logic → the standard tier, security-sensitive/tricky/escalated work → the
  most-capable tier — refined against real tickets over time, and recorded per task in the ledger.
- No cap on `impeccable`'s `overdrive` command — a per-task judgment call like any other
  Enhance-category command, not a tracked/capped resource.
- The VARIANCE/MOTION/DENSITY dial-set is decided once per page — for a Story-batch run, that's
  once at the top of B3.5, directly, since a Story already *is* one page in this pipeline; a solo
  run over one ticket still checks `log-decision` at the Story level first in case a sibling ticket
  outside this run already logged it.
- B7's fix loop, run once over the whole batch's consolidated findings list, caps at 5 rounds —
  each round addresses everything outstanding across every flagged task, not one finding at a time
  — escalating to the user via `AskUserQuestion` on exhaustion rather than forcing a merge through.
- Only four things pause Branch B for the user: an irreversible/destructive op, a
  security-sensitive action, a side effect outside the worktree (push/merge/publish to shared
  state), or a plan so broken every path forward is a guess. Everything else is a judgment call,
  logged as a Ruling. Separately, B3.5's mockup approval holds UI tasks (never backend ones) until
  Saqib approves each mockup in lavish-axi.
- **B3.5 always runs for a batch with any `frontend`/`shared` ticket** — never skipped as a Ruling,
  even when a ticket says "follow existing patterns" (Saqib's standing rule, 2026-12-04).
- Ticket task-subset isolation (Step 5) and baseline-link loading (Step 7) prefer each ticket's own
  embedded `T0xx` list / baseline link when present, falling back to AC-text matching against
  `tasks.md`, or deriving the baseline path directly from the capability/component name, when a
  ticket predates those embeds.
- `build` supersedes both `build-frontend` and `build-backend` outright, for every case, not just
  ticket-driven work — neither is invoked by this skill or offered as a fallback for anything.
- **Graphify is an optional accelerator, never a dependency.** Step 9.5 and every `graph_*` use
  downstream run only when the `graphify` MCP is connected and the target repo is indexed and
  queryable; otherwise the skill runs exactly as it did without it. The graph describes the commit
  it was indexed at, never this batch's edits — so it is used to *plan* (find the code, size the
  blast radius, pick the tests) and to check callers in code the batch didn't touch, while
  `Read`/`Grep` on the worktree stays the source of truth for anything the batch changed.
- **WCAG contrast is checked twice, at two different times, and neither substitutes for the
  other**: once at B3.5 whenever `DESIGN.md`/`.impeccable/design.json` is actually created or
  changed (validates what the design system *declares*), and again, unconditionally, at B6's single
  review pass, for every `frontend`/`shared` task in the batch regardless of whether `reference_urls`
  is set (validates what the real diff *renders*). A failing pairing is fixed by swapping in a token
  the project already declares — never a new/invented color — logged via `log-decision` with the
  before/after ratio. This is a blocking failure at both points, same as a missed AC or a visual
  mismatch.
