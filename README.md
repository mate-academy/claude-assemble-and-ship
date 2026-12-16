# qa-kit

A small Claude Code plugin that helps you review and summarize your code changes. It adds one slash command and one subagent.

## What it does

- Summarizes the changes on your current branch into a short list you can paste into a pull-request description.
- Reviews recently written or edited code for bugs, missing error handling and unclear names, and reports the problems grouped by severity.

## Components

### Command: `/qa-kit:summarize-changes`

Lists each file touched on the current branch with a one-line description of what changed in it. The output is short enough to paste straight into a pull request.

**How to use it:** Run the command from inside a git repository, on the branch you want summarized.

```
/qa-kit:summarize-changes
```

### Agent: `code-reviewer`

A read-only reviewer that looks at recent changes and checks for:

- bugs
- missing error handling
- unclear names

It returns a short list grouped by severity (high, medium, low). Each item names the file and says in one sentence what to fix.

**How to use it:** Claude runs it automatically after you write or edit code. You can also ask for it directly:

```
Review my recent changes
```

or

```
Use the code-reviewer agent on the changes I just made
```

## Installation and testing

To load the plugin locally from the repo root:

```bash
claude --plugin-dir .
```

After you edit any plugin file, run `/reload-plugins` to pick up the changes.
