# qa-kit

A small Claude Code plugin for summarizing and reviewing code changes.

## What it adds

- **`/qa-kit:summarize-changes`** — a slash command that summarizes the changes on the current branch: one line per touched file, short enough to paste into a pull-request description.
- **`code-reviewer`** — a subagent that reviews recent changes for bugs, missing error handling and unclear names, and returns a short list grouped by severity (high, medium, low). It is triggered by asking Claude to review your recent changes, e.g. "Review my recent changes".

## Usage

Load the plugin from the repo root:

```
claude --plugin-dir .
```

Then run the command:

```
/qa-kit:summarize-changes
```

Or ask for a review (Claude should delegate to `code-reviewer`):

```
Review my recent changes
```

After editing plugin files, run `/reload-plugins` to pick up the changes.

## Structure

```
.claude-plugin/plugin.json   # manifest
commands/summarize-changes.md
agents/code-reviewer.md
```
