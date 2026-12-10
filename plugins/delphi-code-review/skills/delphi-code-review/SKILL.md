---
name: delphi-code-review
description: Structured code review for any Delphi / Object Pascal project (VCL, FireMonkey, console, services, servers, libraries, components, IDE plugins) with a detailed Markdown report - correctness, performance, threads, resources, platform/DPI, smells, dead code, symptom patching, duplicates, architecture/API, build/deployment, tests and test quality, docs, improvement concepts. Modes - full, delta, pre-commit, single finding. Uses the Atlas MCP server if available. Use for "review this", "is this clean", "find problems" on .pas/.dpr/.dpk/.dfm/.fmx files.
---

# Delphi Code Review

A code review is not a bug counter but a well-founded second opinion: the user wants to know
where their code stands today, which places will really cause trouble, and what a sensible
way forward looks like. The result is **always a fully written Markdown file**
(named `CODE-REVIEW` or `CODE-REVIEW-<ProjectName>`, a Markdown file with the extension
`.md`), not just a chat reply - except in the
short modes (see "Review modes"). The chat only gets a short summary of the three to five most
important points and a pointer to the file.

## Files of this skill

This skill has two more files in its folder. Read them with the Read tool at these points,
**in every mode**, and read each in full:

- `categories.txt` (in this folder) - the twelve categories with their guiding questions.
  Read it before phase 2 (pre-commit and single finding: before you check anything).
- `report-template.txt` (in this folder) - the report template, how to write it and the
  chat reply. Read it before you write the report or the chat reply.

If the conversation was compacted and their content is no longer in front of you, read them
again before you continue. Never check or write from memory of these files.

## Language

Write the report and all chat replies **in the language the user writes in**. If the user
writes German, the report is German; if English, English. Keep code, identifiers, compiler
messages and rule names unchanged. File names (`CODE-REVIEW`, `CODE-REVIEW-METRICS.csv`)
stay the same in every language. For the CSV, use the decimal and list separators of the
user's locale if known (e.g. `;` and `,` for German Excel), otherwise `,` and `.`.

## Scope and target environment

The skill covers **any Delphi / Object Pascal project**: VCL and FireMonkey (FMX)
applications, console tools, Windows services, servers and server back ends (WebBroker,
DataSnap, RAD Server, DMVCFramework, Horse etc.), DLLs, libraries, components and packages,
and IDE plugins (OTA). Free Pascal/Lazarus code can be reviewed too; mark checks that are
Delphi-specific.

Before checking, **detect the environment** from the project files instead of assuming it:
- Delphi version (`.dproj` `ProjectVersion`, `{$IF CompilerVersion}`, user statement)
- UI framework: `Vcl.*` units / `.dfm` → VCL; `FMX.*` units / `.fmx` → FireMonkey; none →
  non-UI (console, service, server, library)
- Target platforms (`.dproj` platforms: Win32, Win64, macOS, iOS, Android, Linux64)
- Data access library (FireDAC, dbExpress, ADO, UniDAC, Zeos, IBX …)
- Kind of code (see "Context-dependent weighting")

Then apply only the checks that fit. Checks marked **[VCL]**, **[FMX]**, **[Windows]** or
**[Mobile]** apply only in that environment; everything else applies to all. If the
environment cannot be detected and matters for a finding, say which assumption was made.

---

## Review modes

Decide the mode before starting. If the user says nothing: existing report → Delta,
otherwise Full.

| Mode | Trigger | Scope | Result |
|---|---|---|---|
| **Full** | Project/unit without earlier report; "complete review" | All categories, all phases, concepts, roadmap | `CODE-REVIEW` report, detailed |
| **Delta** | an earlier `CODE-REVIEW` report exists in the project; "what has changed" | Like Full, but building on the old report (section "Delta review") | New dated report |
| **Pre-commit** | "quick look", "before commit", "quick check", only changed files | Only changed/named files (uncommitted and staged changes in version control, or user input) plus impact analysis; only severity Critical and High; all categories but without metrics, concepts and roadmap; W findings always | Short report in chat (list with locations); file only on request |
| **Single finding** | "only look at this method/class", a concrete question about one place | Only the named place and its direct callers/callees (`get_call_hierarchy`) | Chat answer with findings and concrete proposal; file only on request |

In pre-commit and single-finding mode the full depth per place still applies - only the scope
is smaller, not the care. If something bigger shows up (architecture, systematic issues),
mention it in one sentence and offer a full review instead of silently widening the scope.

### Arguments (slash command)

When the skill is started as a slash command, the text after the command (usually appended
as `ARGUMENTS: …` at the end of this skill) reads as `[mode] [target]`:

- **Mode** (optional, case-insensitive): `full`, `delta`, `pre-commit` or `single`. If the
  first word is none of these, there is no mode argument: decide the mode by the rule above
  and treat the whole text as target.
- **Target** (optional) - what to review:
  - a path: file, directory or project file (`src/Core`, `Main.pas`, `MyApp.dproj`)
  - a symbol, mainly for single-finding mode (`TMyGrid.Paint`)
  - a repository name as `owner/repo`: review the local checkout whose `origin` remote
    matches - the working directory first, then other checkouts available in the session.
    If there is none, say so and ask for the path instead of reviewing something else.
  - nothing: the project in the working directory
- Anything after that is free text, for example a focus ("mainly performance", see phase 0).

Examples: `full`, `pre-commit`, `full src/Core`, `single TMyGrid.Paint`, `delta owner/repo`.

### Impact analysis (pre-commit, delta, single finding)

A change is as risky as what depends on it - not as large as the diff. So before the actual
review, determine who the change affects and prioritise accordingly:

1. **Determine changed symbols**: from the version control diff (pre-commit: against the last
   commit; delta: against the commit of the last report, if recorded) derive the affected methods, properties, types
   and constants. Classify each: **signature/public API**, **behaviour** (body changed) or
   **purely internal** (private, local).
2. **Find dependents**: with Atlas `get_impact` per changed symbol (callers, overrides,
   interface implementations and form bindings over several levels, plus the affected DUnitX
   tests); for the whole change at once `get_affected_tests`. Older Atlas versions:
   `find_references`, `get_call_hierarchy` and `get_dfm_info`. Without Atlas: `Grep` for the
   identifier across `.pas`, `.dfm` and `.fmx`.
3. **Check test coverage**: is the symbol (or a direct caller) reached by a test (the tests
   `get_impact` / `get_affected_tests` name, or a reference from a DUnitX test unit)? Mark
   changed symbols without any test.
4. **Rate the risk**: high for signature changes on public API, changes to streaming/published
   properties, more than 20 references or more than 5 affected units, behaviour changes
   without test reference; otherwise normal.
5. **Prioritise**: dependents with high risk are read as well (not just the changed file) -
   only the places that use the changed symbol, not the whole unit.

Result as a short table: symbol · kind of change · direct callers · affected units · of which
with test · risk. In pre-commit mode only rows with high risk plus a summary line ("change
touches X units, Y of them without tests"). In delta and full reports the table goes into
section 2 or 3. A signature change on public API without a changelog entry is also an A
finding.

---

## Process in five phases (Full and Delta)

### Phase 0 - Clarify scope (keep it short)

Only ask if it is really unclear. If the user names a unit, a directory or a project, start
right away. Before starting, note internally:

- **Mode** (see above) and **scope**: one unit, one package, a whole project?
- **Focus**: did the user name a focus (e.g. "mainly performance")? Then go deeper there,
  but still cover the other categories.
- **Kind of code**: component/package, application, data access layer, IDE plugin? The
  criteria shift accordingly (see "Context-dependent weighting").

For a whole project with many units: do not read every file completely; first capture the
structure (phase 1), then go into the units that stand out by size, coupling, metrics, hotspot
rank or diagnostics. A review that drowns in reading 80 units delivers no insight.

### Phase 1 - Capture the project

**With Atlas (preferred).** If Atlas (an MCP server named `atlas`, in older versions `delphi`)
is available - tools appear as `mcp__atlas__<tool>`, `mcp__delphi__<tool>` or, via the Atlas
plugin, `mcp__plugin_atlas_atlas__<tool>` - load its usage skill if one exists, then:

1. Read Atlas's `conventions` resource (list the server's resources and pick the one named
   `conventions`) - rule profile, naming conventions and active
   checks of the project. The review judges against *these* conventions, not general
   preferences. Deviations from the project's own rules weigh more than deviations from some
   style guide.
2. `get_diagnostics` on the project or the affected files - the fastest route to warnings,
   hints and rule violations. Have unclear findings explained with `explain_finding`.
3. `get_last_build` - compiler warnings of the last IDE build are first-class review findings
   (uninitialised variables, unused assignments, deprecated calls, implicit string
   conversions).
4. `get_unit_outline` for each relevant unit instead of reading the whole file. This yields
   the overview: which types, how many methods, how long, how many fields.
5. `get_type_hierarchy` for central classes (base components, controllers, data modules),
   `find_references` / `get_call_hierarchy` for coupling analysis, hotspot search and dead
   code inventory (symbols with zero references).
6. `get_dfm_info` / `get_component_info` for forms and components - event handlers,
   component trees, property values, fixed pixel values.
7. Where the Atlas version offers them, prefer these tools to the manual steps below:
   `get_metrics` (method metrics incl. cognitive complexity), `get_architecture` and
   `get_unit_dependencies` (subsystems, cycles, dependency direction), `get_hotspots` (also
   with section `coupling`), `find_unused_code`, `get_doc_coverage`, `get_todos`,
   `get_rationale` (`// WHY:` / `// HACK:` comments: documented workarounds), `get_last_tests`
   and `query_code` for targeted questions ("classes where inherits TForm and methods > 40").
   Name the tool behind each number in the report.

**Atlas missing.** Never set up or start Atlas yourself. Say once in the report header and
in the appendix under "not checked" that the review ran without Atlas, which checks were
therefore less precise, and that Atlas is a separate tool the user can add (project
Atlas-IDE-Expert by xKnockOut).

**Without Atlas.** `Glob` for `**/*.pas`, `**/*.dpr`, `**/*.dpk`, `**/*.dfm`, `**/*.fmx`, `**/*.dproj`;
`Grep` for `uses` sections, class declarations, `with` blocks, `try`/`finally` ratio,
`FreeAndNil`, `Application.ProcessMessages`, `DisableControls`, `TThread`, `Synchronize`,
`CoInitialize`, `CreateFile`, `GetDC`, `Sleep`, `{$WARN`, `Assigned(` etc.; `Read`
selectively for units that stand out. The questions of phase 2 apply unchanged.

**Collect metrics.** With Atlas take them from `get_metrics`, `get_architecture` and
`get_unit_dependencies`; otherwise build the table from the outlines or via script:

- per unit: lines, types, methods, `uses` in interface/implementation, fan-in (how many units
  use it, via `find_references` or `Grep`), fan-out, diagnostic findings
- per method (top 10): lines, nesting depth, estimated cyclomatic complexity (number of
  `if`/`case` branches/`for`/`while`/`repeat`/`and`/`or`/`except` + 1)
- comment density (XML doc comments per public member)
- totals for the metrics history (see phase 4): units, lines, methods, mean and max
  complexity, diagnostics count, number of `with`, number of TODO/FIXME/HACK

These tables go into the report and justify which units were read in depth. Numbers make
prioritisation traceable; "feels big" does not.

**Hotspots from Git history** (only if a repository exists). Size alone says little: a
large, stable unit is harmless; a complex unit that changes all the time is where the next
bugs will come from. With Atlas use `get_hotspots` (units or methods; section `coupling` for
change coupling) and `get_symbol_history` for single methods. Otherwise:

- Change frequency per file for the last 12 months (young projects: whole history):
  count, per unit, the commits that changed it, from the version control history.
  Exclude pure formatting, renaming or mass commits (headers, encoding) where possible,
  otherwise they distort the picture.
- **Hotspot score** = rank by change frequency × rank by complexity (sum or max of cyclomatic
  complexity from the metrics table). The top 5-10 hotspots are preferred for in-depth
  reading, even if they are not the largest units.
- **Change coupling**: files that are changed together unusually often (e.g. in more than half
  of their commits) although there is no direct `uses` relation hint at hidden coupling
  (duplicate, shared knowledge, missing abstraction) - candidate for category 8 or 9.
- Optional: mark files with many commits whose message mentions a fix as defect hotspots.

Without a repository or with a very short history this step is skipped; it is then listed in
the appendix under "not checked".

**Read project and repository.** Briefly check `.dproj`/`.dpk`/`.dpr`: configurations
(Debug/Release), range/overflow checking in Debug, warnings (as errors? switched off?),
`LIBSUFFIX`, platforms (Win32/Win64), search paths, version info, `requires` list. Plus
`.gitignore`, README, changelog, installation guide, DFM format (text/binary) and the state of
the working tree (uncommitted changes, if a repository exists). Findings from this belong in
category 10.

### Phase 2 - Check by category

First read `categories.txt` (in this folder) in full. Then go through each category with its
guiding questions. Not every question leads to a
finding; a category without findings is still mentioned in the report as "checked, nothing
significant", so the user knows it was looked at.

While reading, **always** keep one question in mind: *does this place fix a cause or hide a
symptom?* Everything that looks like the latter goes into category 7 (symptom patching) - in
addition to the finding it otherwise belongs to.

### Phase 3 - Rate findings and second check

Rate every finding by severity **and** effort. A critical finding with low effort goes to the
very top; a cosmetic finding with high effort goes to the bottom or is left out. See "Rating
scheme".

**Independent second check.** Findings with severity *Critical* and all T (thread) and W
(symptom patching) findings with confidence below "high" are checked by a separate agent that
has not seen the review, before they go into the report. Reason: especially with threads and
suspected causes, false alarms arise because a hypothesis forms while reading and then
confirmations are seen. The second checker gets **only** the location (unit, line range,
method), access to the tools (Atlas/files) and the question "Which problem, if any, do you
see at this place?" - **not** the finding itself, so it does not just nod along. Compare its
result with your own:

- confirmed (same problem found) → finding stays, confidence "high, second-checked"
- different problem found → name both views in the finding
- nothing found → finding stays, but with confidence "medium" and the note that the second
  check did not confirm it; for W findings lower the severity by one level

Without an agent tool the step is skipped; this is then listed in the appendix under "not
checked". In pre-commit mode only for critical findings.

### Phase 4 - Write report, log metrics, deliver

Read `report-template.txt` (in this folder) in full. Write the report following its
template, save it as the Markdown file `CODE-REVIEW` (extension `.md`) and hand it over.

**Metrics history.** Additionally append a line to `CODE-REVIEW-METRICS.csv` in the project
directory (create the file if missing; header only once):

```
Date;Mode;Units;Lines;Methods;ComplexityMean;ComplexityMax;Diagnostics;With;Todo;Critical;High;Medium;Low;OpenTotal;WFindings
2026-11-11;Full;42;18350;1210;4,8;37;23;11;17;3;12;20;8;43;5
```

(Example with German separators; see "Language".) In delta mode show the trend from this file
in the report as a small table (last three to five rows); once three or more rows exist,
write one sentence about the direction ("complexity is falling, open findings are
stagnating").

Then the short version in chat, as `report-template.txt` describes under "Chat reply after
delivery".

---

## Delta review

If an earlier report exists, the new report builds on it:

1. Go through all finding numbers of the old report and check: **done**, **partially done**,
   **open**, **no longer relevant** (code removed). For "done" briefly check whether the fix
   really solves the problem or only moves it - a finding "done" by a new workaround is a
   new W finding.
2. New findings get consecutive numbers (after the highest old number per prefix), so numbers
   stay stable across reports.
3. After the summary the report gets a section **"Changes since the last review"** with:
   impact analysis of the changes since then, status table of the old findings, list of new
   findings, metrics trend from `CODE-REVIEW-METRICS.csv`, assessment of whether the roadmap
   was followed, and - for components - incompatible API changes since the last state.
4. Done findings are not written out again in the main part, only listed in the status table.
5. Do not overwrite the old report: save the new report with the date in its name
   (`CODE-REVIEW-2026-11-11`) or, if the user wants, replace `CODE-REVIEW` and keep the
   old one as `CODE-REVIEW-<old date>`. Note the reviewed commit hash in the report header
   so the next delta review knows its baseline.

---

## Context-dependent weighting

| Kind of code | Check especially strictly | Be more lenient with |
|---|---|---|
| Custom component / package (VCL or FMX) | Streaming (`default`, `Loaded`, `Notification`, `DefineProperties`), design-time behaviour, `protected` API, **API stability and changelog**, XML doc, **installability**, paint performance, **DPI/scaling and styles**, GDI handles [VCL], painting workarounds | Global state in the demo project; "dead" code that is public API; extension points not used in the project |
| FMX / cross-platform application | Platform-specific code without `{$IFDEF}`, layouts and scaling, styles, UI thread blocking, mobile lifecycle and permissions, per-platform testing | Windows-only polish |
| Server, service, server back end | Shared state between requests, connection pooling, timeouts, input validation and injection, error responses without internal details, logging, graceful shutdown, service start/stop behaviour | UI topics (none) |
| Console tool / batch job | Exit codes, error output to stderr, parameter validation, behaviour on partial failure (restartable?), large-data memory use | Architecture depth |
| Application with forms | Logic in handlers, god forms, resource cleanup, UI blocking, DPI, `ProcessMessages` plasters, **error messages from the user's view**, **configuration storage**, timeouts | Small duplicates in pure UI handlers |
| Data access layer (dbExpress etc.) | Parameters instead of string SQL, DisableControls, FieldByName, transaction boundaries, connections on exceptions, Close/Open workarounds, connection timeouts, driver deployment | Long SQL constants |
| IDE plugin / OTA | **Unregister notifiers**, **thread safety**, exceptions must not reach the IDE, reentrancy, performance in the editor path, swallowed exceptions as plasters, settings in `HKCU` under the IDE branch | Missing tests |
| Helper unit / library | Cohesion, naming, `const` parameters, correctness at boundaries, documentation, 64-bit, dead code, overengineering | Architecture topics |
| Thread / background code | Everything from categories 3 and 4, cancellation, exception propagation, `Sleep` synchronisation | Style questions |

---

## Rating scheme

**Severity**
- **Critical** - causes misbehaviour, memory/handle leak, crash, deadlock, data loss, security
  hole or massive performance problem in normal operation. Examples: `Create` without `Free`,
  SQL by string concatenation with user input, notifier not unregistered, UI access from a
  worker thread, transaction left open on exception, swallowed access violation,
  configuration destroyed on crash, package not installable.
- **High** - noticeably hinders maintenance or will very likely lead to bugs. Examples: god
  form, circular dependencies, `with` blocks with several objects, duplicated logic, fixed
  pixel values in components, off-by-one in a rarely used path, symptom patching with unknown
  cause, incompatible API change without changelog, binary DFMs, committed build artefacts,
  ineffective test for critical logic.
- **Medium** - readability, consistency, minor performance topics outside hot paths, missing
  tests for non-critical logic, symptom patching with known harmless cause, unclear error
  messages, dead code with dependencies, overengineering with limited reach.
- **Low** - cosmetics, naming, comments, dead code without side effects.

**Effort**: S (< 1 h), M (half to full day), L (several days), XL (refactoring project).

**Confidence**: high / high, second-checked / medium / assumption. If a finding rests on an
assumption (e.g. "probably hot path", "probably Sender is always a TButton", "probably called
from several threads", "suspected cause of the workaround"), say so explicitly. Better write
"probably" than claim something false.

Findings that are pure taste and do not violate the project's Atlas conventions are clearly marked as
"style question" or left out.
