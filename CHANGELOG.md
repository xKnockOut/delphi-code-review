# Changelog

All notable changes to this plugin are listed here.

Note for releases: raise `version` in
`plugins/delphi-code-review/.claude-plugin/plugin.json` with every change to the plugin
after 1.0.0. Installed copies only update when that number changes.

## 1.0.0 - 2026-12-09

Initial release.

- Skill `delphi-code-review` for structured code reviews of Delphi / Object Pascal projects,
  with the modes full, delta, pre-commit and single finding, and slash-command arguments
  `[mode] [target]`.
- The skill is split into three files: `SKILL.md` (process, modes, arguments, rating),
  `categories.md` (the twelve categories) and `report-template.md` (report template, writing
  rules, chat reply). After a conversation is compacted Claude Code keeps only the start of
  an invoked skill, so the long reference parts live in files the skill reads when needed.
- Plugin manifest, marketplace file, example report, README and this changelog.
