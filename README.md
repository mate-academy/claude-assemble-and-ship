
# QA Kit

A lightweight Claude Code plugin for summarizing branch changes
and reviewing code quality.

## Version

0.1.0

## Components

### Command: summarize-changes

Summarizes changes on the current Git branch and provides
a concise, pull-request-ready description of modified files.

Usage:

`/qa-kit:summarize-changes`

### Subagent: code-reviewer

Reviews recent code changes for:

- Bugs
- Missing error handling
- Unclear names

Findings are grouped by severity: high, medium, and low.

The agent uses Read, Grep, and Glob with the Sonnet model.

## Local installation

From the plugin root directory, run:

`claude --plugin-dir .`

## Usage

Run the summarize-changes command:

`/qa-kit:summarize-changes`

To trigger the code-reviewer subagent, ask Claude:

"Review the recent code changes."

## Reloading

After editing plugin components, run:

`/reload-plugins`
