# qa-kit

A small Claude Code plugin that helps you ship pull requests: one slash command to summarize a branch, and one subagent to review recent code changes.

## What it adds

- `/qa-kit:summarize-changes` (slash command): lists every file changed on the current branch with a one-line description each, short enough to paste into a PR description.
- `code-reviewer` (subagent): reviews recent changes for bugs, missing error handling and unclear names, and returns a short list grouped by severity.

## Usage

Load the plugin from the repo root:

    claude --plugin-dir .

Run `/qa-kit:summarize-changes`, or ask Claude to "review my recent changes" to trigger `code-reviewer`. After editing a component, run `/reload-plugins`.
