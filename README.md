# qa-kit

A local Claude Code plugin for a quick look at what just changed.

## What it does

Adds a slash command that summarises the current branch, and a subagent that reviews recent edits.

## Commands

`/qa-kit:summarize-changes` — lists each touched file with a one-line description, short enough for a pull-request body.

## Subagent

`code-reviewer` — checks recent changes for bugs, missing error handling, and unclear names.

Ask Claude to review your recent changes and it should reach for this subagent.

## How to use

From the repo root, load the plugin:

```
claude --plugin-dir .
```

Then run `/qa-kit:summarize-changes`, or ask for a review of recent changes.

After edits, run `/reload-plugins`.
