# qa-kit

qa-kit is a Claude Code plugin for summarising branch changes and reviewing recent code edits.

## Components

- `/qa-kit:summarize-changes` — lists each changed file on the current branch with a concise description, ready to use in a pull request.
- `code-reviewer` agent — reviews recent changes for bugs, missing error handling, and unclear names, then groups findings by severity.

## Use locally

From the repository root, load the plugin with:

```sh
claude --plugin-dir .
```

Run `/qa-kit:summarize-changes` to summarise the current branch. To use the reviewer, ask Claude Code to review your recent changes; it can select the `code-reviewer` agent. After editing the plugin, run `/reload-plugins` to reload it.
