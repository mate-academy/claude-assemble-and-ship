# qa-kit

A Claude Code plugin that bundles branch change summarization and code review helpers.

## Included Components

- **Command:** `/qa-kit:summarize-changes` - Summarizes what changed on the current branch.
- **Subagent:** `code-reviewer` - Reviews recent changes.

## Usage

Load the plugin locally from the repository root:

```bash
claude --plugin-dir .
```

- Run `/qa-kit:summarize-changes` to summarize changes on your branch.
- Ask Claude to review your recent changes to trigger the `code-reviewer` subagent.
- Run `/reload-plugins` after editing any plugin files.
