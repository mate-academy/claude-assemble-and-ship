# qa-kit

A small Claude Code plugin with two quality-assurance helpers: a slash command that summarises what changed on a branch, and a subagent that reviews recent changes for bugs.

## What it adds

| Component | Name | What it does |
|---|---|---|
| Command | `/qa-kit:summarize-changes` | Lists every file touched on the current branch with a one-line description of each change. The output is short enough to paste into a pull-request description. |
| Subagent | `code-reviewer` | A read-only reviewer (Read, Grep and Glob only; it can't edit files). It checks recent changes for bugs, missing error handling and unclear names. It returns a short list grouped by severity (high, medium, low), and each item names the file and gives a one-sentence fix. |

## Install and use

Load the plugin from a local folder:

```
claude --plugin-dir /path/to/qa-kit
```

After you edit a component, run `/reload-plugins` to pick up the change without restarting.

### Summarise a branch

```
/qa-kit:summarize-changes
```

Run it on the branch you're about to open a PR for, and paste the result into the description.

### Review recent changes

Ask Claude to review what you just changed, and it can hand the job to `code-reviewer`:

```
Review my recent changes.
```

Claude decides whether to delegate. To be sure the subagent does the review, name it:

```
Use the code-reviewer agent to review my recent changes.
```

The subagent only has Read, Grep and Glob, so it can't run git. It reviews the files or diff it is given. The subagent is listed as `qa-kit:code-reviewer`.

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json            # name + version (the manifest)
├── commands/
│   └── summarize-changes.md
├── agents/
│   └── code-reviewer.md
└── README.md
```

Only `plugin.json` goes inside `.claude-plugin/`. The component folders sit at the plugin root.

Neither component runs a bundled script, so nothing here needs `${CLAUDE_PLUGIN_ROOT}`. If you add a script later, reference it as `${CLAUDE_PLUGIN_ROOT}/path/to/script` and never use an absolute path.
