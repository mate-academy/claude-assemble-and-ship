# qa-kit

A small Claude Code plugin with two helpers for checking your work before you open a pull request.

## What's in it

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Command | Lists each file touched on the current branch with a one-line description, short enough to paste into a pull request. |
| `code-reviewer` | Subagent | Reviews changed code for bugs, missing error handling and unclear names, and returns a list grouped by severity. |

## Usage

Clone the repo and start Claude Code from its root with the plugin loaded:

```
claude --plugin-dir .
```

To use it in another project, start Claude Code there and pass the path to this repo instead of `.`.

- **Summarise a branch:** run `/qa-kit:summarize-changes`.
- **Get a review:** ask in plain words, for example "Review my recent changes with code-reviewer".

The reviewer can only read and search files. It cannot edit code or run `git diff`, so it helps to name the files you changed.

## Testing

There are no automated tests of what the components answer. Testing is a structure check plus a manual run of each component.

1. **Check the structure** (requires Node.js):

   ```
   node .github/scripts/validate-plugin.js
   ```

   It should print `Plugin looks valid ✓`. It checks that the manifest is valid JSON with a name, that the component folders sit at the root, and that there is at least one component. The same check runs on GitHub on every push and pull request.

2. **Load the plugin** with `claude --plugin-dir .`.
3. **Test the command:** change a file, run `/qa-kit:summarize-changes`, and compare the result with `git status` and `git diff`. Every changed file should be listed, including new ones.
4. **Test the subagent:** ask for a review of a file with a known problem, such as a missing error check. Confirm that `code-reviewer` is used and that it finds the problem.
5. **After editing a component,** run `/reload-plugins` and repeat the relevant step.

## Structure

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
