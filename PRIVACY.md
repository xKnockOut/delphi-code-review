# Privacy and data handling

This applies to the `delphi-code-review` plugin, version 1.0.0 and later.

## Summary

The plugin is a set of text instructions (a skill) for Claude Code. It contains no
programs, scripts or MCP servers, runs no service and stores nothing outside your project.
The author receives no data from it.

## What the skill reads

- Source and project files of the project you ask Claude to review (`.pas`, `.dpr`, `.dpk`,
  `.dfm`, `.fmx`, `.dproj`, README, changelog, `.gitignore` and similar).
- If the project is a Git repository: file names and change counts from the history
  (`git log`, `git diff`, `git status`). Author names and e-mail addresses are not used.
- An earlier review report and `CODE-REVIEW-METRICS.csv`, if present.

## What the skill writes

Only into your project folder:

- `CODE-REVIEW.md` (or a dated copy) - the review report.
- `CODE-REVIEW-METRICS.csv` - one line of metrics per review.

## Commands the skill asks Claude to run

All through Claude Code's normal tools, under your permission settings:

- Git commands to read history and changes (see above).
- Mutation probe (only on suspicion, only with a clean working tree): change one line in the
  code under test, build, run the tests, then revert with `git checkout -- <file>` and check
  the revert.

The plugin ships no code of its own that runs on your machine.

## Atlas (optional)

If you have set up Atlas yourself, the skill uses its tools. Atlas is a separate product and
not part of this plugin. Claude Code starts the Atlas server as a local program on the
machine where Claude Code itself runs (on Windows or Linux), connected over standard
input/output, so the data stays on that machine. The skill passes it file paths, unit and symbol names and, for
checking proposals, short code sketches. What Atlas itself does with data is described by
Atlas.

## Data sent to Claude

Like any work in Claude Code, the files Claude reads during a review are sent to Anthropic's
model as part of the conversation. That is governed by your agreement with Anthropic, not by
this plugin.

## Contact

Questions and issues: <https://github.com/xKnockOut/delphi-code-review/issues>
