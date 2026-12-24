# qa-kit

A Claude Code plugin bundling a branch change summary command and a code review subagent.

## Components

- `commands/summarize-changes.md` — run as `/qa-kit:summarize-changes` to summarise changes on the current branch
- `agents/code-reviewer.md` — subagent triggered when asking Claude to review recent changes

## Local Testing

```bash
claude --plugin-dir .
