# Changelog

All notable changes to this plugin are listed here.

Note for releases: raise `version` in
`plugins/delphi-code-review/.claude-plugin/plugin.json` with every change to the plugin.
Installed copies only update when that number changes.

## 1.0.1 - 2026-12-09

### Added

- Skill: section "Arguments" - the slash command takes `[mode] [target]`, where the target
  is a path, a symbol or a GitHub repository as `owner/repo`.
- README: section "Updating", the argument forms and more usage examples.
- README for the plugin folder.
- This changelog.

### Changed

- Skill: clearer wording of the FireDAC `SilentMode` check.
- README: Atlas is described as "an MCP server named `atlas`".

### Fixed

- LICENSE: removed trailing whitespace on four lines.

## 1.0.0 - 2026-12-09

- Initial release: skill, plugin manifest, marketplace file and example report.
