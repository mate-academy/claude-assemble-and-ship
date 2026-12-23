# smelly

A small Claude Code plugin for checking your work before you open a pull request. It summarises what changed on your branch, and it gives Claude a code-review subagent that flags bugs, missing error handling and unclear names.

## What it adds

| Component | Name | What it does |
|---|---|---|
| Command | `/smelly:summarize-changes` | Lists each file touched on the current branch with a one-line description of the change, short enough to paste into a PR description. |
| Subagent | `smelly:code-reviewer` | Reviews recent changes for bugs, missing error handling and unclear names, and returns findings grouped by severity (high, medium, low). It finds the changes itself with read-only git commands (`status`, `diff`, `log`, `show`). It isn't allowed to commit, push or run other shell commands. |

## Install for local testing

From the root of this repo:

```
claude --plugin-dir .
```

To use it in another project, pass the path to this folder instead:

```
claude --plugin-dir /path/to/claude-assemble-and-ship
```

## Usage

- **Summarise a branch:** run `/smelly:summarize-changes` on a branch with commits or uncommitted changes.
- **Review code:** ask Claude something like "review my recent changes". Claude hands the job to the `code-reviewer` subagent. It also uses that subagent on its own right after it writes or edits code.

If you edit the plugin while a session is open, run `/reload-plugins` to pick up the changes.

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json        # manifest: name, version, description
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

Only `plugin.json` lives inside `.claude-plugin/`. The component folders sit at the repo root.
