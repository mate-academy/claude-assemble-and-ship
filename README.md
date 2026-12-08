# QA Kit
QA Kit is a local Claude Code plugin for preparing a pull request. It does not publish changes.

- `/qa-kit:summarize-changes` lists the touched files and gives one line per change.
- `code-reviewer` checks recent changes for bugs, missing error handling, and unclear names. It reports findings by severity and is limited to read-only tools.

## Local use
1. From this repository root, start Claude Code with `claude --plugin-dir .`.
2. Run `/qa-kit:summarize-changes` to summarize the branch.
3. Ask, “Review my recent changes for bugs and missing error handling.” The description should route the request to `code-reviewer`; inspect its findings before acting on them.
4. Use `/reload-plugins` if you edit the plugin while the session is open.

No marketplace installation or account connection is required. Interactive commands use your Claude account and are optional.

## Validate without a model call
From the repository root, run `node .github/scripts/validate-plugin.js` and `claude plugin validate . --strict`.
