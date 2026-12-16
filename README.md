# qa-kit

A small Claude Code plugin for checking work before it goes into a pull request.
It bundles two pieces:

| Piece | Type | What it does |
|---|---|---|
| `/qa-kit:summarize-changes` | slash command | Lists every file changed on the current branch with a one-line description of each change — short enough to paste into a PR description. |
| `code-reviewer` | subagent | Reviews recent changes for bugs, missing error handling and unclear names, and returns a short list grouped by severity (high, medium, low). It only reads files (`Read`, `Grep`, `Glob`), so it never changes your code. |

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest: name "qa-kit", version 0.1.0
├── commands/
│   └── summarize-changes.md   # the /qa-kit:summarize-changes command
├── agents/
│   └── code-reviewer.md       # the code-reviewer subagent
└── README.md
```

Only `plugin.json` sits inside `.claude-plugin/`; the component folders are at the root.
No component runs a bundled script, so nothing needs `${CLAUDE_PLUGIN_ROOT}`.

## How to use it

1. Load the plugin from the repo root:

   ```
   claude --plugin-dir .
   ```

2. Summarise your branch:

   ```
   /qa-kit:summarize-changes
   ```

3. Get a review — just ask in plain words, for example:

   ```
   Review my recent changes
   ```

   Claude hands the job to the `code-reviewer` subagent and shows its findings.
   The reviewer can only read files, so it can't run `git` itself: name the branch
   or files you want reviewed (for example "compared to main"), and Claude passes
   the changes along.

After editing any plugin file, run `/reload-plugins` to pick up the changes without restarting.
