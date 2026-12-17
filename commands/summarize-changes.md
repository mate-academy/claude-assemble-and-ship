---
description: Summarize the files changed on the current branch, one line each, ready to paste into a PR description
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*)
---
Summarize the changes on the current branch.

List each file that was touched, and give a one-line description of what changed in it. Compare against `main` and include uncommitted and untracked files. Keep the whole thing short enough to paste into a pull-request description.
