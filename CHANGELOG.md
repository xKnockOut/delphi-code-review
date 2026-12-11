# Changelog

All notable changes to this plugin are listed here.

Note for releases: raise `version` in
`plugins/delphi-code-review/.claude-plugin/plugin.json` with every change to the plugin
after 1.0.0. Installed copies only update when that number changes.

## 1.0.3 - 2026-12-11

### Changed

- The skill names Atlas's conventions resource by its name instead of by its address with
  a scheme (which the directory check reads as a web address).
- Version control steps are described in words instead of as shell command lines.

## 1.0.2 - 2026-12-11

### Changed

- More wording the directory check reads as downloads or web addresses removed from the skill
  text: "web back end" is now "server back end", "HTTP clients" are "network clients",
  "tokens" are "access keys", and FireDAC's fetch options are named by what they do.
- A target given as `owner/repo` now means a local checkout with that `origin`; the skill no
  longer clones a repository itself.

## 1.0.1 - 2026-12-10

### Changed

- Plugin files contain no web addresses, install commands or the word "download" any more,
  as Anthropic's directory policy asks: the plugin README points to the repository README,
  the skill names Atlas without a link, and references to other files are plain file names
  instead of Markdown links.
- File names ending in `.md` (the country domain of Moldova) and `X.Free` (`.free` is a
  domain ending too) were read as web addresses by the check. The two supporting files are
  now `categories.txt` and `report-template.txt`, and the skill names the report file
  `CODE-REVIEW` with the extension given separately.
- `plugin.json`: `repository` removed; `homepage` has the same address.

## 1.0.0 - 2026-12-09

Initial release.

- Skill `delphi-code-review` for structured code reviews of Delphi / Object Pascal projects,
  with the modes full, delta, pre-commit and single finding, and slash-command arguments
  `[mode] [target]`.
- The skill is split into three files: `SKILL.md` (process, modes, arguments, rating),
  `categories.txt` (the twelve categories) and `report-template.txt` (report template, writing
  rules, chat reply). After a conversation is compacted Claude Code keeps only the start of
  an invoked skill, so the long reference parts live in files the skill reads when needed.
- Uses the tools of Atlas 2.4 where available (metrics, architecture, hotspots, impact and
  affected tests, unused code, documentation coverage, TODOs, rationale comments, mutants,
  test case suggestions), with the manual steps as fallback. Without Atlas the report says so
  and points to the Atlas releases; the skill never installs Atlas itself.
- Plugin manifest, marketplace file, example report, README, privacy page and this
  changelog.
