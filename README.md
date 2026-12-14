# qa-kit
A Claude Code plugin for understanding and reviewing recent Git changes.
## Components
- `/qa-kit:summarize-changes` — summarizes changes on the current branch.
- `code-reviewer` — reviews recent changes and points out possible issues.


## Usage
Start Claude Code from the repository root:
    claude --plugin-dir .
Run the command:
    /qa-kit:summarize-changes
To use the reviewer, ask Claude to review the recent changes.
Use `/reload-plugins` after editing plugin files.
