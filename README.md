## qa-kit plugin
 
This is a simple helper plugin which is able to:
- summarize what has changed on a branch and
- review the code changes by finding possible bugs, missing error handling, and unclear names.
 
### What's in here
 
#### Commands
 
- `summarize-changes.md` — a slash command that summarizes what changed on a branch

#### Subagents

- `code-reviewer.md` — a subagent that reviews recent changes

### How to use

- Open the repo root
- Load the plugin with `claude --plugin-dir .`
- Run the command as `/qa-kit:summarize-changes`
- Trigger the subagent by asking Claude to review your recent changes (it should reach for code-reviewer)
- Use `/reload-plugins` after edits.
