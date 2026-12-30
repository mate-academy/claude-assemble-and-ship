In this repository there is a plugin named 'qa-kit'. This plugin consists of a command named 'summarize-changes' and an agent named 'code-reviewer'.

The summarize-changes command summarizes all changes made to the current branch. It will list each file and provide a one-line description of what changed. As it is a command, it can be called directly by using /qa-kit:summarize-changes.

The code-reviewer agent reviews changed code for bugs and any unclear names. It should be used after writing or editing code. It will return a list grouped by severity, and for each item it will say what to fix. The agent can be mentioned directly to use it (using qa-kit:code-reviewer), or it can be routed by the main session by asking for a review of changed code after making changes.

The plugin can be loaded when starting claude with:

'claude --plugin-dir .'

This should be done from the repo root.
