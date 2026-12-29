# ship-kit

A small Claude Code plugin for getting a branch ready to ship.

## What it adds

| Component | What it does |
|---|---|
| `/ship-kit:summarize-changes` command | Lists each file changed on the current branch with a one-line description, short enough for a pull request description. |
| `code-reviewer` subagent | Reviews changed code for bugs, missing error handling and unclear names, grouped by severity. It can only read and search files. |

## Use it

From this folder:

    claude --plugin-dir .

To use it on another project, run `claude --plugin-dir /path/to/this/folder` from that project.

- Summarise a branch: `/ship-kit:summarize-changes`
- Review your work: ask "Review my recent changes"

Run `/reload-plugins` after editing the plugin.
