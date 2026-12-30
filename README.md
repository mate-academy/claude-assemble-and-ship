# qa-kit

A small Claude Code plugin for the last step before a pull request: it summarises what changed on your branch and reviews the changed code.

## What's included

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Slash command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request description. |
| `code-reviewer` | Subagent | Checks recent changes for bugs, missing error handling and unclear names, and returns a short list grouped by severity (high, medium, low). It has read-only tools, so it never edits your code. |

## Installation

Clone the repository and start Claude Code with the plugin loaded:

```bash
git clone -b qa-kit-plugin https://github.com/rodriguezbc/claude-assemble-and-ship.git
cd claude-assemble-and-ship
claude --plugin-dir .
```

To use it in another project, run Claude Code from that project and pass the path to your clone:

```bash
claude --plugin-dir /path/to/claude-assemble-and-ship
```

## Usage

**Summarise a branch.** Run the command from the branch you want described:

```
/qa-kit:summarize-changes
```

**Review your changes.** Ask Claude to use the `code-reviewer` subagent:

```
Use the qa-kit:code-reviewer agent to review my recent changes
```

A plain "Review my recent changes" can also trigger it, but Claude may choose a different reviewer, so name the agent when you want this one.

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

## Development

After editing a component, run `/reload-plugins` in Claude Code to pick up the change.

From the repo root, check the plugin structure with the same script that runs in CI:

```bash
node .github/scripts/validate-plugin.js
```
