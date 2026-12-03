# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It summarises what changed on your branch and reviews the code for problems.

## What's included

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Command | Lists each file touched on the current branch with a one-line description of the change, short enough to paste into a pull request. |
| `code-reviewer` | Subagent | Checks recent changes for bugs, missing error handling and unclear names. It only reads files and never edits them. |

## Install

Clone the repository, then load the plugin from its root:

```bash
git clone https://github.com/heshanviraj/claude-assemble-and-ship.git
cd claude-assemble-and-ship
claude --plugin-dir .
```

To use it in another project, start Claude Code there and pass the full path to this folder:

```bash
claude --plugin-dir /path/to/claude-assemble-and-ship
```

The plugin is loaded for that session only.

## Usage

### Summarise your branch

```
/qa-kit:summarize-changes
```

### Review your changes

Ask Claude in plain language, and it can hand the work to the `code-reviewer` subagent:

```
Review my recent changes with the code-reviewer agent
```

You get a short list grouped by severity (high, medium, low). Each item names the file and says what to fix.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin name and version
├── agents/
│   └── code-reviewer.md
├── commands/
│   └── summarize-changes.md
└── README.md
```

## Development

After editing a component, run `/reload-plugins` in Claude Code to pick up the change.

Check the plugin structure with the same script that CI runs on every push and pull request:

```bash
node .github/scripts/validate-plugin.js
```
