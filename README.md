# qa-kit

A small Claude Code plugin for checking your work before you open a pull request.

## What it adds

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Slash command | Lists each file changed on the current branch with a one-line description, short enough to paste into a pull request. |
| `qa-kit:code-reviewer` | Subagent | Reviews changed code for bugs, missing error handling and unclear names, grouped by severity. |

## Try it locally

From the repository root:

```sh
claude --plugin-dir .
```

Then, inside Claude Code:

- Run `/qa-kit:summarize-changes`.
- Ask: "Use the qa-kit:code-reviewer agent to review my recent changes."

The reviewer can read and search files but cannot run commands, so the main session has to tell it which files changed.

After editing the plugin, run `/reload-plugins`.

## Layout

```
.claude-plugin/plugin.json     manifest
commands/summarize-changes.md  slash command
agents/code-reviewer.md        subagent
```
