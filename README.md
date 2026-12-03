# qa-kit

A small Claude Code plugin that bundles a PR-summary command and a code-review subagent.

### What's in here

```
.
├── .claude-plugin/
│   └── plugin.json            # name + version (the manifest)
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md                  # what this plugin does
```

### Components

- `/qa-kit:summarize-changes` — summarises what changed on the current branch: lists each touched file with a one-line description, short enough to paste into a PR description.
- `code-reviewer` subagent — reviews recent changes for bugs, missing error handling, and unclear names, and returns findings grouped by severity. Claude reaches for it automatically when asked to review recent changes.

### Usage

Load the plugin locally from the repo root:

```
claude --plugin-dir .
```

Run the command:

```
/qa-kit:summarize-changes
```

Trigger the subagent by asking Claude to review your recent changes.

Use `/reload-plugins` after making edits to the plugin.
