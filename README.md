# qa-kit

A small Claude Code plugin for the bit right before I open a pull request: see what actually changed on my branch, and get a second pair of eyes on it.

## What's in it

| Piece | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | command | Lists every file touched on the branch with one line on what changed in it. Short enough to paste straight into a PR description. |
| `code-reviewer` | subagent | Reviews the recent changes for bugs, missing error handling and unclear names, and gives a short list grouped by severity (high / medium / low), one sentence per fix. |

## How to use it

Load it from the repo root:

```
claude --plugin-dir .
```

**Summarise a branch**

```
/qa-kit:summarize-changes
/qa-kit:summarize-changes develop
```

With no argument it compares against `main`. Pass another branch name if your base is something else. It only gets read-only git (`diff`, `log`, `status`, `branch`) so it can't change anything.

**Get a review**

You don't call the subagent by name, just ask, for example "review my recent changes". Claude hands it to `code-reviewer`, which runs in its own context on Sonnet, so the review doesn't fill up the main conversation.

After editing any of the files, run `/reload-plugins` instead of restarting.

## Layout

```
.claude-plugin/plugin.json   the manifest (name, version), and the only thing in that folder
commands/summarize-changes.md
agents/code-reviewer.md
```

## Notes on what I changed from the building blocks

- **The reviewer couldn't see the changes.** Its instructions said "look at the recent changes" but it only had `Read`, `Grep` and `Glob`, none of which can run `git diff`. So it would have had to guess which files changed. I gave it `Bash` and told it to stick to read-only git.
- **The command didn't say what to compare against.** "The current branch" compared to what? It now takes an optional base branch through `$ARGUMENTS` and defaults to `main`.
- **No bundled scripts.** Neither piece runs a script, so there's nothing that needs `${CLAUDE_PLUGIN_ROOT}` yet. If I add one later it goes under the plugin folder and gets referenced through that variable, never a hardcoded path.
