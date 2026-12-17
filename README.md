# qa-kit

A small Claude Code plugin for checking your work before you open a pull request. It gives you a command that summarises what changed on your branch and a subagent that reviews recent changes for problems.

## What it adds

### `/qa-kit:summarize-changes` (command)

Summarises the changes on the current branch. You get each file that was touched and a one-line description of what changed in it, short enough to paste into a pull-request description.

```
/qa-kit:summarize-changes
```

### `code-reviewer` (subagent)

Reviews recent changes for bugs, missing error handling and unclear names. It returns a short list grouped by severity (high, medium, low). Each item names the file and says in one sentence what to fix.

- **Tools:** `Read`, `Grep` and `Glob` only. It reads your code but never edits it.
- **Model:** sonnet.
- **How to use it:** ask Claude for a review in plain words, for example *"review my recent changes"*. Claude hands the task to `code-reviewer`. You can also name it: *"use the code-reviewer agent on this branch"*.

## Install and try it locally

From the repo root:

```sh
claude --plugin-dir .
```

Then, inside Claude Code:

1. Run `/qa-kit:summarize-changes`.
2. Ask *"review my recent changes"* and check that Claude uses `code-reviewer`.
3. After editing any plugin file, run `/reload-plugins` to pick up the change.

## Layout

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest: name, version, description
├── commands/
│   └── summarize-changes.md   # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md       # code-reviewer subagent
└── README.md
```

Only `plugin.json` goes in `.claude-plugin/`. The component folders sit at the repo root.

## Validation

On every push, the **Validate plugin** GitHub Actions check (`.github/scripts/validate-plugin.js`) checks the structure. To run it locally:

```sh
node .github/scripts/validate-plugin.js
```
