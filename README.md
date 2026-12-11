# qa-kit

A small Claude Code plugin for the moment just before you open a pull request: it summarises what changed on your branch and reviews the recent code for problems.

## What it adds

| Component | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | Slash command | Lists every file touched on the current branch with a one-line description of the change, short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names, and returns a short list grouped by severity (high, medium, low). It only reads code (`Read`, `Grep`, `Glob`) and never edits it. |

## How to use it

Load the plugin from the root of this repository:

```bash
claude --plugin-dir .
```

Then, inside the session:

- Type `/qa-kit:summarize-changes` to get a summary of the branch.
- Ask Claude to review your recent changes (for example, "review what I just changed"). Claude picks the `code-reviewer` subagent on its own, based on its description.

After editing any file in the plugin, run `/reload-plugins` to pick up the changes without restarting.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest: name, version, description
├── commands/
│   └── summarize-changes.md   # the slash command
├── agents/
│   └── code-reviewer.md       # the subagent
└── README.md
```

Only `plugin.json` lives inside `.claude-plugin/`; the component folders sit at the root.

## Validation

Every push runs the **Validate plugin** check (`.github/workflows/validate.yml`). It confirms that the manifest is valid JSON with a `name`, that the component folders are at the root, and that at least one component is present. You can run the same check locally:

```bash
node .github/scripts/validate-plugin.js
```
