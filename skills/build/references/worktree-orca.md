# B1 and B9, Orca version

`build`'s `SKILL.md` sends you here when its "Orca or Claude?" check found the `orca` CLI
(`command -v orca` succeeds, or `ORCA_*` env vars are set). Without Orca, use
`worktree-claude.md` instead.

**The batch gets its own Orca worktree, with its Jira ticket linked and its own Claude chat running
the pipeline.** Saqib's standing rule (2026-12-04): on SCRUM-435, B1 made the worktree with raw
`git worktree add` and ran everything as subagents of the chat that called `/build`, so the
worktree had no Jira link and no chat of its own to follow from Orca's sidebar.

## When B1 runs

Right after Step 2, not at B1's place in sequence, because the new chat runs the *whole* pipeline
from Step 1, spikes included. Nothing after Step 2 runs in the calling chat unless step 1 below
finds this chat already *is* the batch's build chat. A spike-only solo run never needs a worktree
(Branch A touches no git) and stays in the calling chat.

## B1 — Worktree setup, once for the whole batch

Every flag below is checked against `orca worktree create --help`, `orca agent launch --help` and
`orca reference add --help`; check them again before adding any.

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

**Consent:** Saqib's standing rule above *is* the preference on record, so don't ask before
creating the worktree.

**One worktree, one branch, for the entire batch** — every child ticket's tasks commit to the same
branch, so a Story-batch run produces exactly one PR at B9, not one per ticket (a solo run's branch
still covers just its one ticket).

## B9 — Link the PR to the worktree

As soon as the PR opens, run `orca reference add <PR URL> --worktree path:<worktree path> --json`,
so the sidebar shows ticket and PR together.

## Cleanup

An Orca worktree is removed with `orca worktree rm --worktree path:<path>`, never
`git worktree remove` (see the note in `finishing-a-development-branch.md`).
