# qa-kit

A small Claude Code plugin with a slash command and a subagent that help you review and describe your work before opening a pull request.

## What it adds

| Component | Type | What it does |
|-----------|------|--------------|
| `/qa-kit:summarize-changes` | Slash command | Summarises the changes on the current branch: one line per touched file, short enough to paste into a PR description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names. Returns a short list grouped by severity (high, medium, low), with the file and a one-sentence fix for each item. |

## Usage

Load the plugin from the repo root:

```
claude --plugin-dir .
```

- **Summarise a branch:** run `/qa-kit:summarize-changes`.
- **Review code:** ask Claude to review your recent changes, for example "review my recent changes". Claude should delegate to the `code-reviewer` subagent. It is read-only (`Read`, `Grep`, `Glob`).
- After editing any plugin file, run `/reload-plugins`.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest (name + version)
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

Only `plugin.json` lives inside `.claude-plugin/`; the component folders sit at the repo root.

## Validation

A GitHub Action (**Validate plugin**) checks the manifest and folder layout on every push.
