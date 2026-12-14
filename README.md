# QA Kit

QA Kit is a Claude Code plugin for preparing a pull request. It summarizes the files changed on your branch and provides a read-only code review.

## Load the plugin

From the root of this repository, start Claude Code with the local plugin.

```sh
claude --plugin-dir .
```

After editing the plugin, run `/reload-plugins` in Claude Code to pick up the changes.

## Summarize a branch

Run this command in Claude Code on a branch with changes.

```text
/qa-kit:summarize-changes
```

The command lists each changed file with a one-line description you can use in your pull request.

## Review changes

Ask Claude to review the branch before you submit it. For example, try this prompt.

> Compare my branch with main and ask the qa-kit:code-reviewer subagent to review the changed files.

The reviewer checks for bugs, missing error handling, and unclear names. It groups findings by severity and suggests a fix for each issue. It can read and search files but cannot edit them.
