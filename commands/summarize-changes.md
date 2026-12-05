---
description: Summarise the changes on the current branch for a pull-request description
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), Bash(git symbolic-ref:*)
---
Summarise the changes on the current branch.

Compare against `origin/main`, for example `git diff origin/main...HEAD`. If `origin/main` does not exist, find the default branch with `git symbolic-ref refs/remotes/origin/HEAD` and compare against that. Do not assume a local `main` exists. Also run `git status --short` and mention any uncommitted changes separately.

List each file that was touched, and give a one-line description of what changed in it. Keep the whole thing short enough to paste into a pull-request description.
