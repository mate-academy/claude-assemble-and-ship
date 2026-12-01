# qa-kit

A small Claude Code plugin for everyday quality checks. It helps you write pull-request summaries and review code you just changed.

## What's included

| Type | Name | What it does |
|------|------|--------------|
| Command | `/qa-kit:summarize-changes` | Lists every file touched on the current branch, with a one-line description of each change. The output is short enough to paste into a PR description. |
| Agent | `code-reviewer` | Reviews recent changes for bugs, missing error handling and unclear names. Returns findings grouped by severity (high, medium, low), with the file and a one-sentence fix for each. It only has read access (`Read`, `Grep`, `Glob`), so it never edits your code. |

## Installation

Load the plugin locally from the repo root:

```bash
claude --plugin-dir .
```

After editing any plugin file, run `/reload-plugins` inside Claude Code to pick up the changes.

## Usage

### Summarise your branch

Run the command in a Claude Code session:

```
/qa-kit:summarize-changes
```

Claude lists the changed files and what changed in each one. Paste the result into your PR description.

### Review your changes

Ask Claude in plain language, for example:

```
Review my recent changes
```

Claude delegates the review to the `code-reviewer` agent and shows you its findings. You can also ask for it by name: "use the code-reviewer agent to review my changes".

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json          # plugin manifest (name, version)
├── commands/
│   └── summarize-changes.md # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md     # code-reviewer subagent
└── README.md
```

## Validation

The **Validate plugin** GitHub workflow runs on every push and pull request. It checks that:

- `.claude-plugin/plugin.json` exists, is valid JSON and has a `name`
- the component folders sit at the repo root
- at least one component is present
