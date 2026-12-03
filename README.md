# qa-kit

A small Claude Code plugin for checking your work before opening a pull request.

## What's included

- `/qa-kit:summarize-changes` — a command that lists each file touched on the current branch with a one-line description, short enough to paste into a PR description.
- `code-reviewer` — a subagent that looks for bugs, missing error handling and unclear names, and reports them grouped by severity (high, medium, low). It has read-only tools.

## Usage

From the repository root, load the plugin:

```sh
claude --plugin-dir .
```

Then:

- run `/qa-kit:summarize-changes`;
- ask Claude to review your recent changes to use `code-reviewer`.

After editing the plugin, run `/reload-plugins`.
