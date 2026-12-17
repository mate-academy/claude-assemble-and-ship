# qa-kit

`qa-kit` is a Claude Code plugin for checking your work before you open a pull request. It adds one slash command and one subagent.

## Components

| Component | Type | What it does |
| --- | --- | --- |
| `/qa-kit:summarize-changes` | Slash command | Summarises the changes on the current branch. It lists each file that was touched and gives a one-line description of the change. The output is short enough to paste into a pull-request description. |
| `code-reviewer` | Subagent | Reviews recent changes for bugs, missing error handling and unclear names. It returns a short list grouped by severity (high, medium, low). It has read-only tools (`Read`, `Grep`, `Glob`) and runs on the `sonnet` model. |

## Structure

```
.
├── .claude-plugin/
│   └── plugin.json            # manifest: name and version
├── commands/
│   └── summarize-changes.md   # /qa-kit:summarize-changes
├── agents/
│   └── code-reviewer.md       # code-reviewer subagent
└── README.md
```

## Install for local testing

1. Clone this repository.
2. From the repository root, start Claude Code with the plugin loaded:

   ```sh
   claude --plugin-dir .
   ```

3. After you edit a component, run `/reload-plugins` to load the changes.

## Usage

### Summarise branch changes

Run the command in a git repository:

```
/qa-kit:summarize-changes
```

Paste the output into your pull-request description.

### Review recent changes

Ask Claude for a review, for example:

```
Review my recent changes.
```

Claude gives the task to the `code-reviewer` subagent. You can also name it directly:

```
Use the code-reviewer agent to review my recent changes.
```

The subagent can only read files. It does not change your code.

## Version

0.1.0
