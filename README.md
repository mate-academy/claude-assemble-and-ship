# review-kit

A small Claude Code plugin for checking your work before opening a pull request.

## What it adds

| Piece | Name | What it does |
|---|---|---|
| Command | `/review-kit:summarize-changes` | Lists each file touched on the current branch with a one-line description, short enough for a PR description. |
| Subagent | `code-reviewer` | Reads the changed code and reports bugs, missing error handling and unclear names, grouped by severity. It can only read and search. |

## How to use it

Load it from the repository root:

```
claude --plugin-dir .
```

- Run `/review-kit:summarize-changes`.
- Ask "Review my recent changes"; Claude delegates to `code-reviewer`.
- After editing a plugin file, run `/reload-plugins`.

## Layout

```
.claude-plugin/plugin.json   manifest
commands/                    slash commands
agents/                      subagents
```
