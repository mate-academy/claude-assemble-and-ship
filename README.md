# qa-kit

A small Claude Code plugin for the last step before a pull request. It summarises what changed on your branch, then reviews those changes for problems.

## What it adds

| Component | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes [base]` | Slash command | Lists every file changed on the current branch, with a one-line description of each, short enough to paste into a PR description. Compares against `main` unless you pass another base branch. |
| `code-reviewer` | Subagent | Reviews your recent changes (uncommitted work, or the branch against `main`) for bugs, missing error handling and unclear names. Returns a short list grouped by high / medium / low severity, with the file and a one-line fix for each item. |

Both components are read-only. The command may only run `git diff`, `git log`, `git status` and `git merge-base`. The subagent reads files and uses git only to look at changes. Neither edits your code.

## Install and try it locally

From the root of this repo:

```bash
claude --plugin-dir .
```

Then, inside Claude Code:

- **Summarise a branch:** run `/qa-kit:summarize-changes`, or `/qa-kit:summarize-changes develop` to compare against another branch.
- **Review your changes:** ask in plain language, for example *"review my recent changes"*. Claude hands the job to the `code-reviewer` subagent. You can also ask for it by name: *"use the code-reviewer agent on this branch"*.

After editing any plugin file, run `/reload-plugins` to pick up the change without restarting.

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json          # manifest: name + version
├── commands/
│   └── summarize-changes.md # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md     # code-reviewer subagent
└── README.md
```

Only `plugin.json` lives inside `.claude-plugin/`. The component folders sit at the root. The plugin bundles no scripts, so nothing needs `${CLAUDE_PLUGIN_ROOT}`. If a script is added later, reference it as `${CLAUDE_PLUGIN_ROOT}/scripts/<name>` rather than with a hardcoded path.
