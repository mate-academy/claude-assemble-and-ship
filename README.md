# qa-kit

A small Claude Code plugin that helps review work before opening a pull request.

## What it adds

- **`/qa-kit:summarize-changes`** — command that summarizes the changes on the current branch.
- **`code-reviewer`** — subagent that reviews recent changes and reports issues.

## How to use

1. Load the plugin locally from the repository root:

   ```bash
   claude --plugin-dir .
   ```

2. Run the command:

   ```
   /qa-kit:summarize-changes
   ```

3. Ask Claude to review your recent changes, for example:
   "Review my recent changes". Claude delegates the task to the `code-reviewer` subagent.

After editing plugin files, run `/reload-plugins`.

