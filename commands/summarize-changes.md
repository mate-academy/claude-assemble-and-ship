---
description: Summarise what changed on the current branch, ready to paste into a PR description
argument-hint: "[base branch, default: main]"
allowed-tools: Bash(git diff:*), Bash(git log:*), Bash(git status:*), Bash(git merge-base:*)
---

Summarise the changes on the current branch compared with the base branch given below. If none was given, use `main`.

Use `git log --oneline <base>..HEAD` and `git diff --stat <base>...HEAD` to find what changed, and `git diff <base>...HEAD -- <file>` when you need detail. If there are uncommitted changes (`git status`), mention them separately.

List each file that was touched, and give a one-line description of what changed in it. Keep the whole thing short enough to paste into a pull-request description.

Base branch: $ARGUMENTS
