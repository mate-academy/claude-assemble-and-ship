# qa-kit

A small Claude Code plugin with two quality-assurance helpers: a slash command that summarises the changes on your branch, and a subagent that reviews recently changed code.

**Version:** 0.1.0

## What's included

| Component | Type | Purpose |
|-----------|------|---------|
| `/qa-kit:summarize-changes` | Slash command | Lists each file touched on the current branch with a one-line description of the change. Short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names. Read-only (`Read`, `Grep`, `Glob`), runs on Sonnet. |

## Commands

### `/qa-kit:summarize-changes`

Summarises the changes on the current branch. For every file touched, it gives a one-line description of what changed.

```
/qa-kit:summarize-changes
```

Use it before opening a pull request, then paste the output into the PR description.

## Agents

### `code-reviewer`

A careful reviewer that looks at your recent changes and checks for:

- bugs
- missing error handling
- unclear names

It returns a short list grouped by severity (high, medium, low). Each item names the file and says what to fix in one sentence.

Claude uses it automatically right after you write or edit code. You can also ask for it directly:

```
Review my recent changes
```

or

```
Use the code-reviewer agent on what I just changed
```

## Installation and usage

Install the plugin from this repository's marketplace in one step:

```
/plugin install qa-kit --marketplace tsillan/claude-assemble-and-ship
```

### Local development

From the root of this repository, load the plugin locally:

```
claude --plugin-dir .
```

After editing any plugin file, run `/reload-plugins` to pick up the changes.

## Structure

```
.
├── .claude-plugin/
│   ├── plugin.json              # plugin manifest (name + version)
│   └── marketplace.json         # marketplace listing qa-kit
├── commands/
│   └── summarize-changes.md     # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md         # code-reviewer subagent
└── README.md
```
