# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It summarises what changed on your branch and reviews the code for problems.

## What's included

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request. |
| `code-reviewer` | Subagent | Checks changed code for bugs, missing error handling and unclear names, and groups what it finds by severity (high, medium, low). |

## Load it

From the root of this repo, run:

```
claude --plugin-dir .
```

To use it in another project, start Claude Code there and pass the full path to this folder instead of `.`.

After editing the plugin, run `/reload-plugins` to pick up the changes.

## Use it

**Summarise your branch:**

```
/qa-kit:summarize-changes
```

**Review your changes:** ask Claude in plain words, for example:

```
Use code-reviewer to review my recent changes
```

The subagent can read and search files but can't edit them or run commands, so it reports problems and leaves the fixes to you.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   └── code-reviewer.md
├── commands/
│   └── summarize-changes.md
└── README.md
```
