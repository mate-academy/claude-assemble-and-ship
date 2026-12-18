# qa-kit

A small Claude Code plugin with two helpers for reviewing work on a branch.

## What it adds

| Component | Type | What it does |
| --- | --- | --- |
| `summarize-changes` | Slash command | Lists each file touched on the current branch with a one-line description of the change. Short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling, and unclear names. Returns findings grouped by severity (high, medium, low). |

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin manifest (name, version)
├── commands/
│   └── summarize-changes.md   # /qa-kit:summarize-changes
└── agents/
    └── code-reviewer.md       # code-reviewer subagent
```

## Usage

Load the plugin from the repo root:

```bash
claude --plugin-dir .
```

- **Summarise a branch:** run `/qa-kit:summarize-changes`.
- **Review recent changes:** ask Claude to review your recent changes. It delegates to the `code-reviewer` subagent.

After editing any component, run `/reload-plugins` to pick up the changes.
