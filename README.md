# qa-kit

A small Claude Code plugin (version 0.1.0) that helps review changes on a branch.

## What it adds

- **Command `/qa-kit:summarize-changes`** — lists every file touched on the current branch with a one-line description of each change. The output is short enough to paste into a pull-request description.
- **Subagent `code-reviewer`** — reviews recent changes for bugs, missing error handling and unclear names. It returns a short list grouped by severity (high, medium, low), naming the file and the fix for each item.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin manifest (name, version)
├── commands/
│   └── summarize-changes.md   # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md       # code-reviewer subagent
└── README.md
```

## Usage

From the repository root, load the plugin:

```bash
claude --plugin-dir .
```

- Run the command with `/qa-kit:summarize-changes`.
- Trigger the subagent by asking Claude to review your recent changes; it should use `code-reviewer`.
- After editing plugin files, run `/reload-plugins`.

## Validation

The repository runs a local structure check:

```bash
node .github/scripts/validate-plugin.js
```

It verifies that `.claude-plugin/plugin.json` exists, is valid JSON and has a `name`, that component folders sit at the root rather than inside `.claude-plugin/`, and that at least one component is present.
