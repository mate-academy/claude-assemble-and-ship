# qa-kit

A small Claude Code plugin for checking your work before opening a pull request.

## What it includes

- `/qa-kit:summarize-changes` (command): lists each file touched on the current branch with a one-line description, short enough to paste into a pull-request description.
- `code-reviewer` (subagent): reviews recent changes for bugs, missing error handling and unclear names, grouped by severity.

## How to use it

From the root of this repository, load the plugin:

```
claude --plugin-dir .
```

Then:

- Run `/qa-kit:summarize-changes` to get the summary.
- Ask Claude to "review my recent changes" to use `code-reviewer`.

Run `/reload-plugins` after editing a component.

The reviewer has `Bash` access so it can read `git status` and `git diff`. It is instructed to run only read-only git commands.
