# delphi-code-review

A [Claude Code](https://claude.com/claude-code) skill for structured code reviews of
**Delphi / Object Pascal** projects - VCL and FireMonkey applications, console tools,
services, servers, libraries, components and IDE plugins. It detects the project type,
framework, platforms and data access library first and applies only the checks that fit.

The result is a detailed Markdown report with findings, metrics and concrete improvement
concepts - a well-founded second opinion, not just a list of nitpicks.

The skill answers in the language you write in (e.g. English or German).

## What it checks

| Prefix | Category |
|---|---|
| F | Correctness and robustness - bounds, strings/Unicode, control flow, configuration, timeouts, security |
| P | Performance - strings, UI (VCL/FMX), server code, database (FireDAC, dbExpress, …), algorithms, always with hot-path check |
| T | Thread safety - UI access from threads, Synchronize/Queue, shared data, cancellation |
| R | Resources - objects, GDI, handles, DB transactions, COM, OTA notifiers |
| X | Platform - 64-bit, cross-platform, mobile lifecycle, DPI/scaling, VCL and FMX styles, localisation |
| S | Code smells - structure, overengineering, Delphi specifics, error messages, dead code, component development |
| W | **Symptom patching** - workarounds that hide a cause (always reported, with suspected cause and how to verify it) |
| D | Duplicates - literal, structural, between components, form files |
| A | Architecture, API stability, tests **and test quality** (incl. optional mutation probe) |
| B | Project configuration, version control, installation and deployment |
| K | Documentation |

Plus: improvement proposals as small concepts (goal, target state with code sketch, safety
net tests, steps, effort, risks, alternatives) and a recommended roadmap.

## Review modes

| Mode | When | Output |
|---|---|---|
| **Full** | First review of a unit or project | `CODE-REVIEW.md` |
| **Delta** | A previous `CODE-REVIEW*.md` exists | New dated report with status of old findings and metrics trend |
| **Pre-commit** | "Quick look before commit" | Short chat list: impact analysis, critical/high findings, commit verdict |
| **Single finding** | One method or class | Chat answer with before/after code |

## Features

- **Metrics** per unit and method (lines, nesting, cyclomatic complexity, fan-in/fan-out),
  logged to `CODE-REVIEW-METRICS.csv` for trends across reviews.
- **Hotspots from Git history**: change frequency × complexity, plus change coupling.
- **Impact analysis** ("blast radius") for changed symbols: callers, form file references, test coverage.
- **Independent second check** of critical, thread and symptom-patching findings by a
  separate agent that does not see the original finding.
- **Context-dependent weighting** for components, VCL and FMX applications, servers and
  services, console tools, data access layers, IDE plugins, libraries and background code.

## Requirements

- Claude Code.
- Works with plain file tools (Glob/Grep/Read).
- **Optional: [Atlas](https://github.com/xKnockOut/Atlas-IDE-Expert/releases)** (an MCP server
  named `atlas`, in older versions `delphi`). If available, the skill uses it for diagnostics,
  metrics, architecture and dependencies, hotspots, impact analysis and affected tests,
  unused code, documentation coverage, mutants for test checks, form file info and project
  conventions. Without it, the skill falls back to file tools and says so in the report. The
  skill never installs Atlas itself.
- Git is optional (needed for hotspots, impact analysis and the mutation probe).

## Privacy

The plugin is text instructions only: no scripts, no MCP servers, no service of its own. It
reads your project files, writes only `CODE-REVIEW.md` and `CODE-REVIEW-METRICS.csv` into
your project and sends nothing anywhere itself. Atlas, if you use it, runs locally as its
own program. Details: [PRIVACY.md](PRIVACY.md).

## Installation

### As a plugin (recommended)

```
/plugin marketplace add xKnockOut/delphi-code-review
/plugin install delphi-code-review@xknockout-delphi
```

The skill is then available as `/delphi-code-review:delphi-code-review`, and Claude also
uses it automatically when you ask for a review of Delphi code.

### Manually

Copy `plugins/delphi-code-review/skills/delphi-code-review/` to `~/.claude/skills/`
(for all projects) or to `.claude/skills/` in your project.

## Updating

Claude Code does not update third-party marketplaces automatically unless you turn that on.
To get a new version, run in your shell:

```
claude plugin update delphi-code-review@xknockout-delphi
```

or, inside a session, `/plugin marketplace update xknockout-delphi`. To update
automatically, open `/plugin`, select this marketplace under **Marketplaces** and turn on
auto-update. If you installed the skill manually, copy the folder again.

Changes are listed in the [changelog](CHANGELOG.md).

## Usage

Run it as a slash command, optionally with a mode and a target:

```
/delphi-code-review:delphi-code-review [mode] [target]
```

- `mode`: `full`, `delta`, `pre-commit` or `single` (case-insensitive). Without a mode the
  skill picks Delta if an earlier report exists, otherwise Full.
- `target`: a path (`src/Core`, `Main.pas`), a symbol for single-finding mode
  (`TMyGrid.Paint`) or a repository name as `owner/repo` (a local checkout with that `origin`). Without a target the project in
  the working directory is reviewed.

```
/delphi-code-review:delphi-code-review Full xKnockOut/Atlas-IDE-Expert
/delphi-code-review:delphi-code-review full src/Core
/delphi-code-review:delphi-code-review pre-commit
/delphi-code-review:delphi-code-review single TMyGrid.Paint
```

(If you installed the skill manually, the command is `/delphi-code-review`.)

Or just ask in plain language:

```
Review the unit Main.pas
Do a full review of this project
Quick check before I commit
Only look at TMyGrid.Paint
```

An example report is in [`examples/`](examples/).

## Project detection

The skill reads the project files (`.dproj`, `uses` clauses, `.dfm`/`.fmx`) to find the
Delphi version, UI framework (VCL, FMX or none), target platforms, data access library and
kind of code (component, application, server, library, IDE plugin), and weights its checks
accordingly. You can always state these yourself.

## License

[MIT](LICENSE)
