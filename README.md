# qa-kit

A small Claude Code plugin that helps you review and summarise your work on a branch.

## What it adds

- `/qa-kit:summarize-changes` — slash command that summarises what changed on the current branch: one line per touched file, short enough to paste into a pull-request description.
- `code-reviewer` — subagent that reviews recent changes for bugs, missing error handling and unclear names, and returns findings grouped by severity (high, medium, low).

## Usage

Load the plugin locally from the repo root:

```
claude --plugin-dir .
```

- Run `/qa-kit:summarize-changes` to get a branch summary.
- Ask Claude to "review my recent changes" and it will delegate to `code-reviewer`.
- After editing components, run `/reload-plugins`.

## Structure

```
.claude-plugin/plugin.json
commands/summarize-changes.md
agents/code-reviewer.md
```
