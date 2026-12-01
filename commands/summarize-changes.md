---
description: Summarise what changed on the current branch, ready to paste into a PR description
argument-hint: "[base branch, default main]"
allowed-tools: Bash(git diff:*), Bash(git log:*), Bash(git status:*), Bash(git branch:*)
---
Summarise the changes on the current branch.

Compare it against the base branch "$ARGUMENTS" (use `main` if that's empty): look at `git log <base>..HEAD` and `git diff <base>...HEAD`, plus anything not committed yet from `git status`.

List each file that was touched, and give a one-line description of what changed in it. Keep the whole thing short enough to paste into a pull-request description.
