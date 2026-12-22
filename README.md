# qa-kit

A small Claude Code plugin for checking your work before you open a pull request.

## What's included

| Component | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | Slash command | Lists the files changed on the current branch, with a one-line description of each. |
| `code-reviewer` | Subagent | Reviews changed code for bugs, missing error handling and unclear names. |

## Getting started

Clone this repository, then start Claude Code from the project you want to work on, pointing it at the plugin folder:

```sh
claude --plugin-dir /path/to/qa-kit
```

To try it inside this repository, run `claude --plugin-dir .` from the repository root.

## Usage

**Summarise your changes**

```
/qa-kit:summarize-changes
```

The output is short enough to paste into a pull-request description.

**Review your changes**

Ask Claude in plain language:

```
Use the code-reviewer agent to review my recent changes.
```

Findings are grouped by severity (high, medium, low), each naming the file and the suggested fix.

The reviewer can only read and search files. It cannot run Git or edit anything, so if it misses a change, tell it which files to review.

## Project layout

```
.claude-plugin/plugin.json      Plugin name and version
commands/summarize-changes.md   Slash command
agents/code-reviewer.md         Subagent
```

After editing a component, run `/reload-plugins` in Claude Code to load the change.
