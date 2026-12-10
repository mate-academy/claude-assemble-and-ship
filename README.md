# qa-kit

A small Claude Code plugin for reviewing and summarising work on a branch.

## What it adds

| Component | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | Slash command | Lists every file touched on the current branch with a one-line description of each change. Short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names. Returns findings grouped by severity (high, medium, low), naming the file and a one-sentence fix for each. |

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest: name and version
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

Only `plugin.json` lives in `.claude-plugin/`. The component folders sit at the root.

## Usage

Load the plugin from the repository root:

```bash
claude --plugin-dir .
```

Then:

- **Command:** run `/qa-kit:summarize-changes` on a branch with changes.
- **Subagent:** ask Claude to review your recent changes, for example "review my recent changes for bugs". Claude should delegate to `code-reviewer`.

After editing any plugin file, run `/reload-plugins` inside Claude Code to pick up the changes.

## Validation

The repository runs `.github/scripts/validate-plugin.js` on every push. It checks that the manifest exists, is valid JSON and has a `name`, that no component folder is inside `.claude-plugin/`, and that at least one component is present. Run it locally with:

```bash
node .github/scripts/validate-plugin.js
```
