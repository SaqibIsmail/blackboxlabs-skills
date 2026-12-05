# Setup — commands to run in a target repo

Run these once per repo, before using `/build` there.

## 1. Prerequisites

- **`define-project`** must have already run (`PROJECT.md` with `stack` filled in) — `build` reads
  `PROJECT.md.stack` at Step 1 of every ticket, then again directly (never trusting a cached claim)
  in Branch A's stack-fidelity check, and B3.5's design read draws on `PROJECT.md`'s ticketing
  config too.
- **`log-decision`** — queried at the start of every ticket (ticket → story → epic → company
  walk-up, plus a blocker's own vault file when one is linked) and written to throughout: Branch
  A's verify entry, B3.5's per-page surface-brief cache, B8's deviation log, B9's finish entry.
- **Direct Jira REST access, not `jira-integration`/MCP** — a `.env` file in the target repo with
  `JIRA_API_TOKEN` set (matching `PROJECT.md.ticketing.auth_env`), gitignored. `build` authenticates
  with HTTP Basic Auth (`ticketing.jira_email`:`$JIRA_API_TOKEN`) directly against
  `https://<ticketing.jira_site_url>/rest/api/3/...` for every ticket read/write, comment, and
  transition — no MCP server or installed `jira-integration` skill involved. Confirm
  `curl -u "$JIRA_EMAIL:$JIRA_API_TOKEN" ".../rest/api/3/myself"` returns your real account before
  running `/build` for the first time.
- **A worktree tool, for Branch B (task/bug tickets) only** — spike tickets (Branch A) never touch
  git, so this isn't needed to run `build` against a research spike. Three ways to satisfy it,
  in priority order:
  - **Orca** (`command -v orca`): B1 makes the batch's worktree with `orca worktree create`, links
    its Jira ticket and starts a Claude chat in it that runs the whole pipeline. The repo is
    registered with `orca repo add --path <repo>` the first time if it isn't already. Absent in
    cloud sessions, which fall through to the next two.
  - This harness's own native worktree tool (commonly surfaced as `EnterWorktree`/`ExitWorktree`)
    — check your Claude Code client's own tool list; if present, nothing further to install.
  - No native tool available: the manual `git worktree add` fallback, fully documented in this
    skill's own `skills/build/references/using-git-worktrees.md`. Nothing to install — just read
    it once so the directory-selection and `.gitignore` safety steps are followed correctly.
- **Playwright** — Branch A's `research-reference` dispatch needs it for live-site inspection. This
  is the same pipeline dependency `research-reference/SETUP.md` already documents, not a new one
  `build` introduces: a Playwright-capable MCP server already configured in this harness, or the
  `playwright` npm package it documents installing directly. Confirm `research-reference` itself is
  set up before running `build` against a `research-mechanism`-labeled spike ticket.
- **`impeccable` + `design-taste-frontend`** — for `frontend`/`shared`-scope task/bug tickets only
  (B3.5's surface-brief + design-read step). Same external skills and install commands
  `build-frontend/SETUP.md` already documents, carried over unchanged — `build` forks the
  ticket-scoped content built on top of these, not the skills themselves.
- **`lavish-axi`** — B3.5 opens each UI mockup for approval with `npx -y lavish-axi <file>` and
  waits with `npx -y lavish-axi poll <file>`. Nothing to install (it runs through `npx`), and the
  `lavish` skill isn't needed: a fresh worktree may not have it, so `build` calls the CLI directly.

## 2. Install the dependency skills

```bash
npx impeccable install
```

Interactive — it detects your harness (Claude Code, Cursor, etc.) and asks project vs global
scope. Choose project-scoped for a single repo.

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

## 3. Install build itself

```bash
npx skills add https://github.com/SaqibIsmail/blackboxlabs-skills --skill "build"
```

If `npx skills` isn't available, copy it manually instead:

```bash
git clone https://github.com/SaqibIsmail/blackboxlabs-skills.git /tmp/blackboxlabs-skills
cp -r /tmp/blackboxlabs-skills/skills/build your-project/.claude/skills/build
```

This pulls in `skills/build/references/` too (`using-git-worktrees.md`,
`finishing-a-development-branch.md`, and the ECC pattern files) — nothing separate to fetch for
those.

## 4. Reload the harness

Restart or reload your Claude Code session in this repo so the newly installed skill is picked up.

## 5. Run it

```
/build SCRUM-19
```

Pass a ticket key **or a Story key**, not free text. A Story key runs every `To Do` child under it
as one batch (one worktree, one PR); a Subtask/Task/Bug key runs solo, the same mechanics over a
batch of one. Either way, `build` reads each ticket's `type` label to fork: every `spike`-labeled
ticket in the batch runs research-only first (Branch A — no code, no worktree, dispatches into
`research-reference`/`research-ux`), then every `task`/`bug`-labeled ticket runs through the shared
worktree → implement (whole batch, back-to-back) → review (once, over the whole batch) → fix-loop
→ finish engine (Branch B) — forking only the implementer's and reviewer's brief *content* by each
ticket's `scope` label (`frontend`/`backend`/`shared`), never the control flow itself.

If `.build/<story-key-or-ticket-key>/progress.md` already exists in the repo from an earlier
interrupted run, `/build SCRUM-19` resumes it — it reads the ledger and picks up at the first task
without a `complete` line, rather than re-dispatching tasks already done.
