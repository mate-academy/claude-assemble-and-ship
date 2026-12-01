# qa-kit

A small Claude Code plugin for the end of a piece of work: summarise what changed on your branch, and get a quick review before you open a pull request.

## What it adds

| Component | Name | What it does |
|---|---|---|
| Command | `/qa-kit:summarize-changes` | Lists every file touched on the current branch with a one-line description of the change, short enough to paste into a PR description. |
| Subagent | `code-reviewer` | Reviews recent changes for bugs, missing error handling and unclear names. Returns a short list grouped by severity (high / medium / low), naming the file and the fix. Read-only: it can only use `Read`, `Grep` and `Glob`. |

## Use it

Load the plugin from this folder:

```bash
claude --plugin-dir .
```

- **Summarise a branch:** run `/qa-kit:summarize-changes`.
- **Review your changes:** ask Claude something like "review my recent changes". It hands the job to the `code-reviewer` subagent. You can also ask for it by name: "use the code-reviewer agent".

After editing any plugin file, run `/reload-plugins` to pick up the changes.

## Layout

```
.claude-plugin/plugin.json   # manifest: name, version, description
commands/summarize-changes.md
agents/code-reviewer.md
```

Only `plugin.json` lives in `.claude-plugin/`; the component folders sit at the root.
