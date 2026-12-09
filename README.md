# qa-kit

A Claude Code plugin that helps you check your work before opening a pull request. It summarizes the changes on your branch and reviews recent code.

## What's inside

| Component           | Type          | What it does                                                             |
| ------------------- | ------------- | ------------------------------------------------------------------------ |
| `summarize-changes` | Slash command | Lists each touched file with a one-line description of the change        |
| `code-reviewer`     | Subagent      | Checks recent changes for bugs, missing error handling and unclear names |

## Run locally

Clone this repository, then run from its root:

```bash
claude --plugin-dir .
```

To use the plugin in another project, start Claude Code there and pass the path to this repository:

```bash
claude --plugin-dir /path/to/claude-assemble-and-ship
```

## Usage

### Summarize changes

```
/qa-kit:summarize-changes
```

Returns a short summary you can paste into a pull request description.

### Review code

Ask Claude in plain language:

```
Review my recent changes
```

Claude delegates the work to the `code-reviewer` subagent, which returns a list of issues grouped by severity: high, medium and low. The subagent has read-only tools, so it does not edit your code.
