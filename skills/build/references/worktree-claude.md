# B1 and B9, Claude version

`build`'s `SKILL.md` sends you here when its "Orca or Claude?" check found no `orca` CLI: a cloud
session, or a Mac without Orca. With Orca, use `worktree-orca.md` instead.

The whole run stays in the chat that called `/build`. B1 runs at its own place in sequence.

## B1 — Worktree setup, once for the whole batch

Per `using-git-worktrees`: detect existing isolation first (`GIT_DIR`/`GIT_COMMON`); if none, use
this harness's own native worktree tool (`EnterWorktree`/`ExitWorktree`) rather than raw
`git worktree add`, and the run carries on in this chat.

**Consent:** get it before creating a worktree if no preference is already on record.

**One worktree, one branch, for the entire batch** — every child ticket's tasks commit to the same
branch, so a Story-batch run produces exactly one PR at B9, not one per ticket (a solo run's branch
still covers just its one ticket).

## B9

Nothing extra: no worktree link step.
