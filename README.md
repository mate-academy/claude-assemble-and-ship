# pr-ready

A small Claude Code plugin for the last step before a pull request: write up what a branch changes, and get the changed code reviewed.

## What it adds

| Piece | Name | What it does |
|---|---|---|
| Slash command | `/pr-ready:summarize-changes` | Lists every file touched on the current branch with a one-line description of each change, short enough to paste into a pull-request description. |
| Subagent | `code-reviewer` | Reads the changed code and returns a short list of bugs, missing error handling and unclear names, grouped by severity. It can only read files, never edit them. |

## Try it locally

From the root of this repo:

```bash
claude --plugin-dir .
```

To use it on another project, start Claude Code in that project and point at this folder:

```bash
claude --plugin-dir /path/to/claude-assemble-and-ship
```

After editing a plugin file, run `/reload-plugins` to pick up the change without restarting.

## How to use it

1. Commit your work on a branch.
2. Run `/pr-ready:summarize-changes` and paste the result into your pull request.
3. Ask for a review: `Use the code-reviewer agent to review my recent changes.`

Name the agent when you ask. On a very small diff, a plain "review my changes" is often answered by the main session without starting the subagent.

`code-reviewer` has no shell, so it cannot run `git diff` itself. The main session passes it the diff or the names of the changed files.

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   └── code-reviewer.md
├── commands/
│   └── summarize-changes.md
└── README.md
```

Neither piece runs a bundled script, so nothing here needs `${CLAUDE_PLUGIN_ROOT}`. A hook or script added later should be referenced through it.

## Check the structure

```bash
node .github/scripts/validate-plugin.js
```

The same check runs on every push and pull request.
