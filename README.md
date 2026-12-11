# qa-kit

A small Claude Code plugin that helps with reviewing and summarising code changes. It bundles one slash command and one subagent.

## What's included

### `/qa-kit:summarize-changes` (command)

Summarises the changes on the current branch. It lists each file that was touched and gives a one-line description of what changed in it. The output is kept short enough to paste into a pull-request description.

### `code-reviewer` (subagent)

Reviews recent changes for bugs, missing error handling, and unclear names. It returns a short list grouped by severity (high, medium, low); each item names the file and says what to fix in one sentence. It is read-only (tools: `Read`, `Grep`, `Glob`) and runs on the `sonnet` model.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin manifest (name + version)
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

## Usage

### Load the plugin locally

From the repository root:

```
claude --plugin-dir .
```

### Run the command

Inside Claude Code, run:

```
/qa-kit:summarize-changes
```

### Trigger the subagent

Ask Claude to review your recent changes, for example:

```
Review my recent changes.
```

Claude should delegate the review to the `code-reviewer` subagent.

### Reload after edits

After changing any plugin file, reload the plugin without restarting:

```
/reload-plugins
```
