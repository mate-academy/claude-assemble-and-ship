# QA Kit — Claude Code Plugin

A lightweight Claude Code plugin for summarizing branch changes and reviewing code.

## Features

### 1. Summarize Changes

Command: `/qa-kit:summarize-changes`

Summarizes the changes on the current branch:
- Lists every changed file.
- Provides a one-line description of each change.
- Produces a concise summary suitable for a pull request description.

### 2. Code Reviewer

Agent: `code-reviewer`

Reviews recent code changes for:
- Potential bugs.
- Missing error handling.
- Unclear names.

Findings are grouped by severity: high, medium, and low. Each finding identifies the affected file and suggests what to fix.

## Usage

Load the plugin from the repository root:

```bash
claude --plugin-dir .
```

Run the command:

```text
/qa-kit:summarize-changes
```

To use the code reviewer, ask Claude to review your recent changes. Claude can delegate the task to the `code-reviewer` agent.

After editing plugin components, reload plugins with:

```text
/reload-plugins
```

## Plugin Structure

```text
.
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

## Version

`0.1.0`