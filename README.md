# qa-kit

A small Claude Code plugin for reviewing and describing your own changes before you open a pull request.

## What it adds

| Component | Name | What it does |
|---|---|---|
| Slash command | `/qa-kit:summarize-changes` | Lists every file touched on the current branch with a one-line description of what changed. The output is short enough to paste into a pull-request description. It compares against `origin/main` (falling back to the default branch), reports uncommitted changes separately, and only runs read-only git commands (`git diff`, `git status`, `git log`, `git symbolic-ref`). |
| Subagent | `code-reviewer` | Reviews recent changes for bugs, missing error handling and unclear names. Returns a short list grouped by severity (high, medium, low), each item with the file and a one-sentence fix. It reads code (`Read`, `Grep`, `Glob`) and has `Bash` access to find the changes; its instructions limit it to read-only git commands. |

## Structure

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

Only `plugin.json` lives in `.claude-plugin/`; the component folders sit at the repository root.

## Install and use

Load the plugin from a local checkout (run the command from the repository root):

```
claude --plugin-dir .
```

Then:

1. Run `/qa-kit:summarize-changes` on a branch with changes to get a pull-request summary.
2. Ask Claude to "review my recent changes". It should hand the work to the `code-reviewer` subagent.
3. After editing a component, run `/reload-plugins` to pick up the changes.

## Validation

The **Validate plugin** GitHub check runs on every push. It checks that `.claude-plugin/plugin.json` exists and has a `name`, that component folders are not inside `.claude-plugin/`, and that at least one component is present. You can run the same check locally:

```
node .github/scripts/validate-plugin.js
```
