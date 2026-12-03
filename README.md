# qa-kit

A small Claude Code plugin that helps with pre-PR quality checks: summarise what changed on a branch, and get a quick code review of recent edits.

## What's included

### Command: `/qa-kit:summarize-changes`

Summarises the changes on the current branch. It lists each touched file with a one-line description of what changed, short enough to paste into a pull-request description.

### Subagent: `code-reviewer`

Reviews recently changed code for bugs, missing error handling, and unclear names. It returns a short list grouped by severity (high, medium, low), naming the file and the fix for each item. It is read-only (`Read`, `Grep`, `Glob`). Claude uses it automatically after code is written or edited. You can also ask directly, e.g. "review my recent changes".

## Load it locally

From the repo root:

```bash
claude --plugin-dir .
```

Then run `/qa-kit:summarize-changes`, or ask Claude to review your recent changes. After editing plugin files, run `/reload-plugins`.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```
