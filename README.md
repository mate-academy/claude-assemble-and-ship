# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It summarises the changes on your branch and reviews changed code.

## What it adds

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Slash command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request description. |
| `code-reviewer` | Subagent | Checks recent changes for bugs, missing error handling and unclear names, and groups findings by severity (high, medium, low). It can read and search files, but not edit them. |

## How to use it

Load the plugin from the repository root:

```
claude --plugin-dir .
```

After editing the plugin, run `/reload-plugins`.

### Summarise your changes

```
/qa-kit:summarize-changes
```

### Review your changes

The reviewer is a subagent, not a slash command. Ask for it in plain words:

```
Review my recent changes with the code-reviewer agent.
```
