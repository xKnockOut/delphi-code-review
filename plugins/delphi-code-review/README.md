# delphi-code-review

A Claude Code plugin with one skill: a structured code review for Delphi / Object Pascal
projects (VCL, FireMonkey, console tools, services, servers, libraries, components and IDE
plugins). The result is a detailed Markdown report with findings, metrics and improvement
concepts.

## Install

In a Claude Code session (2.1.275 or later):

```
/plugin install delphi-code-review --marketplace xKnockOut/delphi-code-review
```

On older versions, add the marketplace first:

```
/plugin marketplace add xKnockOut/delphi-code-review
/plugin install delphi-code-review@xknockout-delphi
```

## More

- **Command:** `/delphi-code-review:delphi-code-review [mode] [target]`
- **Skill:** [`skills/delphi-code-review/SKILL.md`](skills/delphi-code-review/SKILL.md)
- **Documentation, installation and examples:**
  <https://github.com/xKnockOut/delphi-code-review#readme>
- **Changes:** <https://github.com/xKnockOut/delphi-code-review/blob/main/CHANGELOG.md>
- **License:** MIT
