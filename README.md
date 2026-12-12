# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It adds one slash command and one subagent.

## What's inside

| Component | Type | What it does |
| --- | --- | --- |
| `summarize-changes` | Slash command | Lists every file changed on the current branch with a one-line description of each change, short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names, and returns findings grouped by severity (high, medium, low). |

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # plugin manifest: name, version, description
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

## Install and run locally

From the repository root:

```bash
claude --plugin-dir .
```

After editing any plugin file, run `/reload-plugins` inside Claude Code to pick up the changes.

## Usage

**Summarise the branch** - run the namespaced command:

```
/qa-kit:summarize-changes
```

**Review recent changes** - ask Claude in plain language, for example "review my recent changes". Claude should reach for the `code-reviewer` subagent; to be sure, name it directly ("use the code-reviewer subagent to review my changes"). The subagent only reads code (it has the `Read`, `Grep` and `Glob` tools) and never edits files.
