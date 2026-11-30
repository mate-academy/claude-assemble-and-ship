# review-kit

A small Claude Code plugin that helps you wrap up a branch: summarise what changed and get a quick code review before opening a pull request

## What's included

| Component | Type | What it does |
| --- | --- | --- |
| `/review-kit:summarize-changes` | Command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request |
| `code-reviewer` | Subagent | Checks recent changes for bugs, missing error handling and unclear names, and groups findings by severity |

## Usage

Load the plugin from the repository root:

```bash
claude --plugin-dir .
```

To use it on another project, run this from that project and pass the path to this repository:

```bash
claude --plugin-dir /path/to/claude-assemble-and-ship
```

Summarise the current branch:

```
/review-kit:summarize-changes
```

Review your work by asking Claude, naming the files you changed if you know them:

```
Review my recent changes with the code-reviewer agent
```

The subagent can only read and search files (`Read`, `Grep`, `Glob`), so it can't edit your code or run git itself

After editing the plugin, run `/reload-plugins` to pick up the changes

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```
