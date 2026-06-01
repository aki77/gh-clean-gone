# gh-clean-gone

A [GitHub CLI](https://cli.github.com/) extension that deletes local branches
whose upstream has been deleted (shown as `[gone]` in `git branch -v`), along
with any worktrees attached to them.

This is handy after merging pull requests: the remote branch is removed, but the
local branch lingers. `gh clean-gone` cleans them all up in one command.

## Installation

```sh
gh extension install aki77/gh-clean-gone
```

## Usage

```sh
# Update gone status first (marks branches whose remote was deleted)
git fetch --prune

# Preview what would be removed
gh clean-gone --dry-run

# Delete the gone branches and their worktrees
gh clean-gone
```

### Flags

| Flag | Description |
| --- | --- |
| `-n`, `--dry-run` | Show what would be removed without deleting anything. |
| `-h`, `--help` | Show help. |

## How it works

A branch is "gone" when its tracking remote branch no longer exists. The
extension:

1. Finds branches marked `[gone]` via `git branch -v`.
2. For each one, removes its worktree first (`git worktree remove --force`) if
   it has one — the main worktree is never touched.
3. Force-deletes the branch (`git branch -D`).

## License

MIT
