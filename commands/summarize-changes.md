---
description: Summarize the files changed on the current branch, one line each, ready to paste into a PR description
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Read
---
Summarize the changes on the current branch.

1. Run `git status` to list modified, deleted and untracked files.
2. Run `git diff main` to see changes to tracked files, both committed on this branch and uncommitted.
3. `git diff` does not show untracked files, so open each untracked file with the Read tool to see its contents.

List each file that was touched, and give a one-line description of what changed in it. Keep the whole thing short enough to paste into a pull-request description.
