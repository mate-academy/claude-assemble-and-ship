# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It summarises what changed on your branch and reviews the changed code.

## What's included

| Component | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | Slash command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request description. |
| `code-reviewer` | Subagent | Looks for bugs, missing error handling and unclear names, and groups the findings by severity (high, medium, low). |

## Installation

Clone this repository, then start Claude Code from the repo root with the plugin loaded:

```bash
claude --plugin-dir .
```

To use it on another project, start Claude Code in that project and pass the path to your clone:

```bash
claude --plugin-dir /path/to/qa-kit
```

## Usage

### Summarise your branch

```
/qa-kit:summarize-changes
```

### Review your code

Ask Claude for a review:

```
Review my recent changes
```

Claude should hand the task to `code-reviewer`. To make sure it does, name the agent:

```
Use the code-reviewer agent to review my recent changes
```

The reviewer can only read and search files (`Read`, `Grep`, `Glob`). It cannot edit your code or run commands such as `git diff`, so name the changed files in your request if Claude doesn't pass them on.

## Development

After editing a command or agent, run `/reload-plugins` to pick up the changes.

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin name and version
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```
