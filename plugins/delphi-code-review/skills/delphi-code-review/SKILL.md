---
name: delphi-code-review
description: Structured code review for any Delphi / Object Pascal project (VCL, FireMonkey, console, services, servers, libraries, components, IDE plugins) with a detailed Markdown report - correctness, performance, threads, resources, platform/DPI, smells, dead code, symptom patching, duplicates, architecture/API, build/deployment, tests and test quality, docs, improvement concepts. Modes - full, delta, pre-commit, single finding. Uses the Atlas MCP server if available. Use for "review this", "is this clean", "find problems" on .pas/.dpr/.dpk/.dfm/.fmx files.
---

# Delphi Code Review

A code review is not a bug counter but a well-founded second opinion: the user wants to know
where their code stands today, which places will really cause trouble, and what a sensible
way forward looks like. The result is **always a fully written Markdown file**
(`CODE-REVIEW.md` or `CODE-REVIEW-<ProjectName>.md`), not just a chat reply - except in the
short modes (see "Review modes"). The chat only gets a short summary of the three to five most
important points and a pointer to the file.

## Language

Write the report and all chat replies **in the language the user writes in**. If the user
writes German, the report is German; if English, English. Keep code, identifiers, compiler
messages and rule names unchanged. File names (`CODE-REVIEW.md`, `CODE-REVIEW-METRICS.csv`)
stay the same in every language. For the CSV, use the decimal and list separators of the
user's locale if known (e.g. `;` and `,` for German Excel), otherwise `,` and `.`.

## Scope and target environment

The skill covers **any Delphi / Object Pascal project**: VCL and FireMonkey (FMX)
applications, console tools, Windows services, servers and web back ends (WebBroker,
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
| **Full** | Project/unit without earlier report; "complete review" | All categories, all phases, concepts, roadmap | `CODE-REVIEW.md`, detailed |
| **Delta** | `CODE-REVIEW*.md` exists in the project; "what has changed" | Like Full, but building on the old report (section "Delta review") | New dated report |
| **Pre-commit** | "quick look", "before commit", "quick check", only changed files | Only changed/named files (`git diff --name-only`, `git status` or user input) plus impact analysis; only severity Critical and High; all categories but without metrics, concepts and roadmap; W findings always | Short report in chat (list with locations); file only on request |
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
  - a GitHub repository as `owner/repo`: review the checkout whose `origin` remote matches -
    the working directory first, then other checkouts available in the session. If there is
    none, clone it if the session can; if that fails, say so and ask for the path instead of
    reviewing something else.
  - nothing: the project in the working directory
- Anything after that is free text, for example a focus ("mainly performance", see phase 0).

Examples: `full`, `pre-commit`, `full src/Core`, `single TMyGrid.Paint`, `delta owner/repo`.

### Impact analysis (pre-commit, delta, single finding)

A change is as risky as what depends on it - not as large as the diff. So before the actual
review, determine who the change affects and prioritise accordingly:

1. **Determine changed symbols**: from `git diff` (pre-commit: against `HEAD`; delta: against
   the commit of the last report, if recorded) derive the affected methods, properties, types
   and constants. Classify each: **signature/public API**, **behaviour** (body changed) or
   **purely internal** (private, local).
2. **Find dependents**: with Atlas `find_references` and `get_call_hierarchy` (callers, two
   levels up); for published properties and event handlers also form files (`.dfm`/`.fmx`, `get_dfm_info`).
   Without Atlas: `Grep` for the identifier across `.pas`, `.dfm` and `.fmx`.
3. **Check test coverage**: is the symbol (or a direct caller) referenced from a test unit
   (DUnitX fixtures, test project)? Mark changed symbols without any test reference.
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

**With Atlas (preferred).** If Atlas (an MCP server named `atlas`) is available - tools appear as
`mcp__atlas__<tool>` or, via the Atlas plugin, `mcp__plugin_atlas_atlas__<tool>` - load its usage
skill if one exists, then:

1. Read the resource `atlas://conventions` - rule profile, naming conventions and active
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

**Without Atlas.** `Glob` for `**/*.pas`, `**/*.dpr`, `**/*.dpk`, `**/*.dfm`, `**/*.fmx`, `**/*.dproj`;
`Grep` for `uses` sections, class declarations, `with` blocks, `try`/`finally` ratio,
`FreeAndNil`, `Application.ProcessMessages`, `DisableControls`, `TThread`, `Synchronize`,
`CoInitialize`, `CreateFile`, `GetDC`, `Sleep`, `{$WARN`, `Assigned(` etc.; `Read`
selectively for units that stand out. The questions of phase 2 apply unchanged.

**Collect metrics.** Build a metrics table from the outlines or via script:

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
bugs will come from. Therefore:

- Change frequency per file for the last 12 months (young projects: whole history):
  `git log --since="12 months ago" --format= --name-only -- "*.pas" | sort | uniq -c | sort -rn`.
  Exclude pure formatting, renaming or mass commits (headers, encoding) where possible,
  otherwise they distort the picture.
- **Hotspot score** = rank by change frequency × rank by complexity (sum or max of cyclomatic
  complexity from the metrics table). The top 5-10 hotspots are preferred for in-depth
  reading, even if they are not the largest units.
- **Change coupling**: files that are changed together unusually often (e.g. in more than half
  of their commits) although there is no direct `uses` relation hint at hidden coupling
  (duplicate, shared knowledge, missing abstraction) - candidate for category 8 or 9.
- Optional: mark files with many "fix" commits (`git log --grep="fix" -i`) as defect
  hotspots.

Without a repository or with a very short history this step is skipped; it is then listed in
the appendix under "not checked".

**Read project and repository.** Briefly check `.dproj`/`.dpk`/`.dpr`: configurations
(Debug/Release), range/overflow checking in Debug, warnings (as errors? switched off?),
`LIBSUFFIX`, platforms (Win32/Win64), search paths, version info, `requires` list. Plus
`.gitignore`, README, changelog, installation guide, DFM format (text/binary) and the state of
the working tree (`git status`, if a repository exists). Findings from this belong in
category 10.

### Phase 2 - Check by category

Go through each category with the guiding questions below. Not every question leads to a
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

Write the report following the template below, save it as `CODE-REVIEW.md` and hand it over.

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

Then the short version in chat.

---

## Categories and guiding questions

### 1. Correctness and robustness (prefix F)

Real bugs are the most valuable part of a review. Actively look for them, don't just find
them by chance:

**Bounds and arithmetic**
- Off-by-one: `for I := 0 to Length(A)` instead of `High(A)` or `Length(A)-1`; `Copy`/`Pos`
  with 0- vs. 1-based indices (strings are 1-based, `TStringHelper` is 0-based - mixing them
  is a classic).
- Integer overflow (sums, multiplications in `Integer` instead of `Int64`), division by zero
  without check, `Round` vs. `Trunc` (banker's rounding!).
- Float comparisons with `=` instead of `SameValue`/epsilon; `Currency` vs. `Double` for money.
- `Result` not set on all paths (the compiler only warns sometimes).
- Unchecked return values of API calls (Win32 functions, `FileExists` before open).

**Strings and Unicode**
- `Length` in characters vs. bytes with `TEncoding`, `AnsiString`, `RawByteString`, `PAnsiChar`.
- Implicit conversions `string` ↔ `AnsiString` (data loss, compiler warnings W1057/W1058).
- Forgotten `SizeOf(Char)` in `Move`/`FillChar` on strings.
- Locale-dependent conversions (`StrToFloat` with `FormatSettings`, date formats).

**Control flow and state**
- Side effects in functions named like pure queries (`IsValid` changes state).
- `Exit` inside `try/finally` (correct, but often misunderstood) vs. `Exit` before the `try`
  with an object already created (leak).
- `case` without `else` on enumerations that will be extended later.
- Event handlers triggered recursively (`OnChange` sets text → `OnChange`).
- Missing `Assigned(FOnEvent)` before the call.
- Order dependencies in creation/destruction (owner before child, notifier before object).

**Configuration and environment**
- Settings (INI, registry, JSON, XML): is there a default for every key if it is missing? Are
  read values validated (range, type, path exists), or does the program crash on a broken
  file?
- Storage location: per user (`TPath.GetHomePath`, `%APPDATA%`) vs. per machine
  (`%PROGRAMDATA%`) vs. next to the EXE (fails under `Program Files` without admin rights).
  Registry branch `HKCU` vs. `HKLM` and 32/64-bit redirection (`KEY_WOW64_64KEY`).
- Migration: what happens when the format changes - version number in the file, conversion
  of old values, or silent ignoring?
- Writing: atomic (temp file + rename), or can a crash while saving destroy the
  configuration? Concurrent access by several instances?
- Secrets (passwords, tokens) in plain text - see also security; mention DPAPI
  (`CryptProtectData`) as an alternative.
- Environment dependencies: fixed paths, drive letters, assumptions about installed software,
  network drives, rights.

**External calls and failure behaviour**
- Database connections, HTTP clients (`TNetHTTPClient`, Indy), sockets, COM servers: is there
  an explicit timeout (connect and response), or does the code rely on defaults - which may
  mean "wait forever" and a frozen UI?
- What happens when the dependency fails: lost DB connection, server not reachable, file
  share gone? Is there a defined behaviour (error message, retry with limit, offline mode),
  or an unhandled exception deep in the call stack?

**Security**
- SQL by string concatenation with input (injection) - always parameters.
- Path traversal: file names from input without `TPath.Combine`/check for `..`.
- Plain-text passwords or keys in INI, registry, DFM, constants.
- `ShellExecute`/`CreateProcess`/`WinExec` with unchecked parameters.
- Buffer operations with `PChar`, `Move`, `FillChar`, `StrCopy` without length checks.
- `Random` for tokens/IDs instead of cryptographic randomness.
- Deserialisation or DFM streaming of foreign data.

### 2. Performance (prefix P)

Delphi code is rarely "slow because Delphi", but slow because of a few well-known patterns.
Look for them:

**Strings and memory**
- String concatenation in loops (`S := S + ...`) instead of `TStringBuilder` or a
  pre-sized buffer.
- `Format` in hot paths where a simple comparison would do.
- Unnecessary copies: missing `const` on string, array, record and interface parameters.
  Every missing `const` is a reference count or a copy.
- Dynamic arrays growing in loops with `SetLength(A, Length(A)+1)`.
- `TList<T>` / `TDictionary<K,V>` without preset `Capacity` when the size is known.
- Object creation inside loops that could happen outside.

**UI (VCL and FMX)**
- `Application.ProcessMessages` as a workaround - almost always a sign of missing separation
  of logic and UI (and a case for category 7).
- Bulk changes to lists/grids/memos without `BeginUpdate`/`EndUpdate` (VCL:
  `Items.BeginUpdate`; FMX: `BeginUpdate` on the control or `TListView`/`TListBox`).
- `Invalidate`/`Repaint` in loops or in property setters without value comparison
  (`if FValue <> Value then`).
- Custom components: `Paint` with expensive preparation (fonts, brushes, paths, bitmaps) on
  every call instead of caching. [VCL] `WMPaint`/GDI+ objects, missing `csOpaque`, canvas
  access without `Lock`, double buffering missing or duplicated. [FMX] heavy work in
  `OnPaint`, `Canvas.BeginScene`/`EndScene` misuse, effects and animations on many controls.
- Bitmaps with wrong pixel format or scaled on every paint.
- Component lookup via `FindComponent` or iterating `Components[]` in hot paths.
- [FMX] deeply nested layouts (`TLayout` in `TLayout` …) and many styled controls in lists
  instead of `TListView` with item appearances; style lookups (`FindStyleResource`) in hot
  paths.

**Non-UI and server code**
- Per-request creation of expensive objects (connections, HTTP clients, regex, JSON
  serialisers) instead of pooling or reuse.
- Logging or string formatting in hot request paths without level check.
- Blocking calls in request handlers without timeout; unbounded queues or caches.

**Database (all data access libraries)**
- Dataset loops without `DisableControls`/`EnableControls`.
- `FieldByName` in loops instead of `TField` references obtained once.
- N+1 queries: detail query per master record.
- Unnecessary `Open`/`Close`, missing `Prepared`, `ClientDataSet` with `ApplyUpdates` per
  record instead of batched.
- dbExpress: unidirectional cursors where code tries to scroll back;
  `TSQLDataSet` + `TClientDataSet` + `TDataSetProvider` loading everything instead of using
  `PacketRecords`.
- FireDAC: `FetchOptions` (`Mode`, `RowsetSize`) unsuitable for the data volume; missing
  Array DML for bulk inserts; many small statements in a tight loop without
  `ResourceOptions.SilentMode := True` (FireDAC otherwise shows the wait cursor around
  potentially long-running actions, which slows such loops down).

**General**
- Algorithmic complexity: nested loops over lists where a dictionary would do; linear search
  in sorted data.
- Exceptions as control flow (`try ... except` in loops for expected cases).
- Synchronous I/O in the main thread (network, file, DB) that should be a `TTask` or
  `TThread` - but only recommend it if thread safety is realistic.

For every performance finding state **whether it is in a hot path**. String concatenation in
initialisation code that runs once is not a finding. Use `get_call_hierarchy` to check who
calls the method before treating it as a hotspot.

### 3. Thread safety (prefix T)

Only relevant if threads, tasks, timer callbacks or asynchronous callbacks occur - but then
thoroughly. Especially important for IDE plugins and background indexers.

- UI access from worker threads (VCL or FMX controls, canvas, `Application`, `Screen`) -
  only via `TThread.Synchronize`/`Queue` (or `PostMessage` [Windows]). Also indirectly: a
  worker firing an event whose handler writes to the UI.
- Server code: shared state between requests (global variables, data module fields in
  WebBroker/DataSnap, class variables) without protection; one DB connection used by
  several request threads.
- `Synchronize` vs. `Queue`: `Synchronize` from a thread the main thread is waiting for →
  deadlock.
- Shared data without protection (`TMonitor`, `TCriticalSection`, `TMREWSync`,
  `TInterlocked`). Which fields are read/written from several threads? List them in a table
  in the report.
- `FreeOnTerminate := True` while keeping a reference (dangling pointer).
- Thread cancellation: `Terminate` is set but `Terminated` never checked; waiting without
  timeout; thread not terminated in a form's destructor.
- Race conditions on cancel/restart (old run delivers its result after the new start -
  generation counter or cancellation token missing).
- `TTask`/`TParallel` without exception handling (exceptions vanish or appear at `Wait`).
- Non-thread-safe RTL objects shared (`TStringList`, `TDictionary`, DB connections,
  `FormatSettings`).
- COM: `CoInitialize`/`CoUninitialize` per thread, apartment model.
- Timers (`TTimer`) as pseudo threading with reentrancy problems (`Enabled := False` at the
  start).

### 4. Resources (prefix R)

Memory leaks are well known; the other resources are often overlooked.

- Objects: `Create` without `try/finally ... Free`; double free through owner **and** manual
  `Free`; objects with owner `nil` that are never freed; `Free` without `FreeAndNil` where
  the reference lives on. Interface and object references mixed on the same object (reference
  counting breaks).
- [Windows] GDI objects: `CreateFont`, `CreatePen`, `CreateCompatibleDC`, `GetDC` without
  `DeleteObject`/`ReleaseDC`; handles from `SelectObject` not restored. Icons
  (`DestroyIcon`), regions, cursors.
- File and kernel handles: `CreateFile`, `FindFirst` without `FindClose`, mutexes, events,
  pipes, `LoadLibrary` without `FreeLibrary`.
- Database: connections, datasets, transactions left open on exceptions (`StartTransaction`
  without `finally Rollback`); cursors not closed.
- COM: `CoInitialize` without `CoUninitialize`, `OleVariant` lifetime, interfaces living past
  `Application.Terminate`.
- Timers that are not stopped; hooks (`SetWindowsHookEx`) without unhook; IDE notifiers (OTA)
  without `RemoveNotifier` - this freezes or crashes the IDE.
- Registrations without counterpart: `RegisterClass`/`UnRegisterClass`, message handlers,
  `Screen.OnActiveFormChange` assignments, clipboard formats.
- `inherited Destroy` forgotten or in the wrong place; destructor accessing uninitialised
  fields (on an exception in the constructor the destructor is called!).

### 5. Platform, DPI and compatibility (prefix X)

- **64-bit**: `Integer` instead of `NativeInt`/`NativeUInt` for pointer arithmetic, handles,
  `WParam`/`LParam`, `SetWindowLong` instead of `SetWindowLongPtr`; `Pointer(Integer(...))`
  casts; `SizeOf` assumptions in records; inline assembler.
- **Cross-platform** (if more than Windows is targeted): Windows-only units (`Winapi.*`,
  `Vcl.*`, `ComObj`) outside `{$IFDEF MSWINDOWS}`; path separators and case-sensitive file
  systems (`TPath`, `PathDelim`); line endings (`sLineBreak`); `Char`/encoding assumptions
  when reading files; `Extended` precision differs per platform; platform-specific code
  without a fallback branch.
- **[Mobile]** app lifecycle (`IFMXApplicationEventService`: saving state on background,
  releasing resources), permissions requested at runtime, blocking the UI thread (ANR on
  Android), file locations (`TPath.GetDocumentsPath`), memory pressure.
- **[FMX] scaling and styles**: fixed sizes instead of layouts/anchors/`Align`; style
  lookups by name that break with another style; custom drawing ignoring the current style
  or scale (`Canvas.Scale`); different behaviour per platform not tested.
- **[VCL] High DPI**: fixed pixel values in custom components (borders, icon sizes, paint logic)
  without `ScaleValue`/`FCurrentPPI`; `ChangeScale` not overridden; bitmaps without variants
  for 150 %/200 %; per-monitor-v2 behaviour on monitor change; `Font.Height` vs.
  `Font.Size`; `TImageList` without `TVirtualImageList`. In DFMs check `PixelsPerInch` and
  hard sizes with `get_dfm_info`.
- **[VCL] styles**: components painting `clBtnFace`/`clWindow` directly instead of
  `StyleServices.GetSystemColor`; `seClient`/`seFont`/`seBorder` ignored; custom components
  without style hook; dark mode behaviour.
- **Delphi version**: deprecation warnings (`TStringList.Text` semantics, `AnsiStrings`,
  `IOUtils` vs. old functions), `{$IF CompilerVersion}` switches that are no longer needed;
  features of current Delphi versions that would simplify the code (inline variables,
  multi-line strings, record helpers, generic methods).
- **Localisation**: hard-coded UI texts instead of `resourcestring`; date, number, separator
  formats; `AnsiUpperCase` vs. `UpperCase` vs. `ToUpper`.
- **Operating system**: hard-coded paths (`C:\`, `Program Files`, `/home/...`), registry
  branches [Windows], assumptions about admin rights, OS versions.

### 6. Code smells (prefix S)

**Structure**
- Very long methods (guideline: > 60 lines) and very large units (> 1500 lines) or classes
  with > 30 methods. Use the numbers from the metrics table.
- Deep nesting (> 3 levels of `if`/`for`/`with`).
- `with` blocks - a real source of bugs in Delphi (hidden identifiers, hard to read, debugger
  problems). Always name them; severity depends on complexity.
- Long parameter lists (> 5) - sign of a missing record or object.
- God objects: forms or data modules mixing business logic, data access and UI. The most
  common topic in VCL and FMX applications; in servers the equivalent is the web module or
  resource class doing everything.
- Logic in event handlers (`Button1Click` with 200 lines) instead of callable methods.

**Overengineering (too much instead of too little)**
Missing structure is a problem, but so is structure that carries nothing. For every
abstraction ask: *could this be simpler without losing anything?*
- Interfaces or abstract base classes with exactly one implementation and no testing need
  (mock) - "for later" is not a reason.
- Factory, builder, strategy, observer etc. for a single case; registration or plugin
  mechanisms without a second participant.
- Generics where only one type is ever used; configurability (properties, options, events)
  that is used nowhere.
- Pass-through methods and classes that only forward to another method without adding
  anything; layers that only copy data around.
- A custom component where a frame, an action or an existing VCL/FMX component with property
  settings would do; a custom helper where the RTL already has one (`TPath`,
  `TStringHelper`, `TArray.Sort`, `System.Generics.Collections`).
- Home-made threading, caching or event infrastructure for a problem a `TTask`, a
  `TDictionary` or a `TNotifyEvent` solves.

If a clearly simpler implementation is possible, it is **named first as the main result** -
before individual findings on the overloaded code, because most of those disappear with the
simplification. Include a short sketch of the simple version and what goes away. Careful
with components and libraries: extension points for users (virtual methods, events,
`protected` API) are not overengineering, even if the project itself does not use them.
Findings go under prefix S, on architecture level under A.

**Delphi specific**
- `try/except` with an empty block or a bare `Exit` (swallowing exceptions).
- Circular `uses` relations via `implementation` sections as a permanent solution.
- Global variables and global form instances used across unit boundaries
  (`Form1.Edit1.Text` from another unit).
- Magic numbers and strings, especially repeated literals.
- Typecasts without check (`TButton(Sender)` instead of `Sender as TButton` or an `is`
  check) where `Sender` can vary.
- Outdated APIs: `ShortString`, `GetMem` without `FreeMem` pair, direct `Windows.` calls
  where the RTL has an abstraction.
- Variant use without need.
- Compiler hints and warnings that are ignored or suppressed with `{$WARN ... OFF}`.
- Unsafe code without stated invariants: `Move`, `FillChar`, pointer arithmetic, `absolute`,
  hard casts, inline assembler and `{$R-}`/`{$Q-}` blocks should carry a comment explaining
  why they are safe (sizes, alignment, lifetime). Missing justification is a finding.
- Logging: `OutputDebugString`/`ShowMessage`/`Writeln` as debug leftovers; no consistent
  logging strategy; logs without context (which component, which record).

**Error messages and exceptions from the user's point of view**
- Messages the end user sees: understandable, without internal identifiers
  (`'FQueryCache nil in TDataCtrl.Load'`), without stack dumps, with a hint what to do
  ("File is read-only - please remove write protection" instead of "Error 5").
- Technical details belong in the log, not the dialog; both must be linkable by an ID or a
  timestamp.
- `except on E: Exception do ShowMessage(E.Message)` in non-UI code; exceptions passed on
  without context ("Access violation" tells the user nothing).
- Enrich context instead of losing it: `Exception.RaiseOuterException` /
  `E.InnerException`, custom exception classes with fields (file name, record ID),
  `raise ... at ReturnAddress` for the correct call site.
- Consistent language, `resourcestring` for texts, same tone and form in all messages.
- Exception classes: a hierarchy (`EAppError` → `EDataError` → …) so callers can catch
  specifically instead of `on E: Exception` everywhere.
- Diagnosability: can a crash at a customer site be reconstructed from log and bug report?
  Exception reporting tool (madExcept, EurekaLog or similar), map file or debug info in
  release builds, version number in the bug report.

**Dead code**
- Methods, properties, fields, constants and types without use: with Atlas `find_references`
  with zero hits (for published properties and event handlers check DFMs first -
  `get_dfm_info`). Without Atlas: `Grep` for the identifier across all `.pas`, `.dfm` and `.fmx`.
- Unused units in `uses` (compiler hint H2443 or Atlas rule), especially those forcing
  unnecessary dependencies or package `requires`.
- Unreachable branches (`if False`, `case` on constants, code after `Exit`/`raise`),
  `{$IFDEF}` branches for symbols that are defined nowhere.
- Events declared but never fired; properties set but never read (or vice versa).
- Commented-out blocks, "old versions" of methods (`DoSomethingOld`, `DoSomething2`).
- Careful with components: public API without use *in the project* is not dead if it is
  meant for users of the component. Then only note "unused in project, probably API".

The inventory goes into the appendix as a table; the main part only contains findings that
cause dependencies or mislead readers.

**Component development**
- `published` properties without `default` or without matching initialisation in the
  constructor (DFM streaming becomes unnecessarily large or wrong).
- Property setters without `if FValue <> Value then`.
- Missing `Notification` handling for references to other components (dangling pointer after
  deleting in the designer).
- `Loaded` not overridden although properties depend on each other.
- Missing `csDesigning` behaviour (code touching network/DB/files at design time).
- `RegisterComponents` in the runtime unit instead of a separate design unit/package.
- Wrong base class (`TCustomXxx` vs. `TXxx`), missing `protected` section so descendants
  cannot customise anything.
- Owner/parent confusion, painting outside `Paint`.
- Streaming compatibility: renamed or removed published properties without
  `DefineProperties` redirection (old DFMs no longer load).
- Designer behaviour: copy/paste, undo, several instances on one form, frames, `Parent`
  change at runtime.
- Keyboard and focus: `TabStop`, `csSetCaption`, `KeyDown`/`DialogChar` handling,
  accessibility (`WM_GETOBJECT`, screen readers) for input components.

Atlas note: many of these points are delivered directly by `get_diagnostics` if the
corresponding rules are active in the project. Mark findings from Atlas as such in the report
(name the rule) - the user can then fix them automatically with `apply_code_action`.

### 7. Symptom patching (prefix W)

Code that suppresses a symptom instead of fixing the cause is a finding of its own and is
**always reported**, even if the place "works". Such places are expensive: they hide the real
bug, it reappears elsewhere, and later nobody dares to remove them.

**How to recognise symptom patching**
- `try/except` around a place that should not fail - instead of clarifying why it fails.
  Especially: empty `except` blocks, `except end;`, `on E: EAccessViolation`.
- `if Assigned(X)` checks where `X` should always be assigned by design - the check hides a
  lifetime or ordering bug.
- `if X <> nil then X.Free` or `FreeAndNil` as protection against double free instead of
  clarifying ownership.
- `Sleep(...)`, `Application.ProcessMessages`, `Repaint` or `Update` as a means to make "it
  work" - sign of timing, reentrancy or threading problems.
- Retry loops ("works the second time"), retry counters without error analysis.
- Correcting values afterwards (`if Index < 0 then Index := 0`, `if Width > 10000 then
  Width := 100`) instead of preventing them from being wrong.
- Reloading data, clearing caches, `Refresh`/`Close`+`Open` to get rid of an inconsistent
  state whose cause is unknown.
- Suppressing compiler warnings with `{$WARN ... OFF}` or `{$HINTS OFF}` instead of fixing them.
- Flags like `FUpdating`, `FInNotify`, `FIgnoreNextChange` that catch reentrancy caused by a
  wrong event structure. (An `FUpdating` flag can be legitimate - what matters is whether it
  is a concept or a plaster.)
- Comments that give it away: `// no idea why, but otherwise it crashes`, `// hack`,
  `// workaround for ...` without reference to a cause, `// should not happen`.
- Special-case branches for individual callers, components or records
  (`if Name = 'Form3' then ...`).
- `ProcessMessages` or `Sleep` in destructors or on shutdown so threads "can finish".
- Painting workarounds: double `Invalidate`, `Parent.Repaint`, manual background clearing
  because a `csOpaque`/`WM_ERASEBKGND` problem was not understood.
- DB: `Close`/`Open` instead of `Refresh`, repeated `Prepare`, `ProcessMessages` in dataset
  loops, ending transactions twice "to be safe".

**What the finding looks like**
Every W finding names three things: the **symptom** the place suppresses (what would happen
without it?), the **suspected cause** with reasoning and confidence, and the **way to fix
the cause** - including how to verify the suspicion (breakpoint, log, `get_call_hierarchy`,
test). If the cause cannot be determined, say so and name the information needed instead of
guessing. A deliberate, documented workaround for a known VCL/FMX/RTL/third-party problem is
**not** symptom patching - mark it as "documented workaround" and only check whether it is
still needed.

In the chat after delivery list the W findings **separately**, not just in the report.

### 8. Duplicates (prefix D)

Duplicates are a problem where a change must be made in two places and one is forgotten.
Look for:

- **Literal duplicates**: identical blocks (or identical except for identifiers) in several
  methods or units. `Grep` for characteristic lines (unusual calls, error message texts, SQL
  fragments); with Atlas `find_references` check whether a helper method already exists but
  is not used everywhere.
- **Structural duplicates**: same sequence (open - loop - process - close), same
  `try/finally` scaffolding, same validation logic with other field names. Candidate for a
  generic method, a `TProc` parameter or a base class.
- **Duplicates between components**: several custom components with their own copy of
  theme/colour/paint logic instead of a shared base class or controller.
- **Form duplicates**: event handlers with the same content for several controls (sign of a
  missing shared handler or an action).
- **Constants and literals**: the same string, the same number in several units.
- **DFM duplicates**: identically configured components in many forms - candidate for a
  custom component or a frame.

For every duplicate: list the locations (unit, line range), estimate the similarity (literal
/ structural), and propose concretely **where** the shared version belongs (existing unit,
new helper unit, base class).

### 9. Architecture and API (prefix A)

This is about the big picture: layers, dependencies, extensibility, testability, interface
stability.

- **Layering**: is there a recognisable separation of UI (forms), logic and data access? Or
  does the form call SQL directly? For components: separation of runtime and design code
  (two packages)?
- **Dependency direction**: sketch a dependency graph with Atlas (`get_unit_outline` →
  `uses`, `find_references`) or `Grep`. Name cycles. Check whether low-level units (helpers,
  data access) depend on high-level units (forms) - that is always the wrong way round.
- **Coupling**: fan-in/fan-out from the metrics table, change coupling from the Git history.
  Which units know too many others? Which class is referenced from everywhere? Are there
  "hub units" connecting everything with everything?
- **Cohesion**: do units and classes do one thing? Or is `Utils.pas` a dumping ground?
- **Extensibility**: for components - can someone derive without changing the source
  (virtual methods, `protected` access, events)? For applications - how hard is it to add a
  new data source or a new form?
- **State**: where does state live? Global variables, singletons, class variables, data
  modules as global storage?
- **Error handling as a concept**: is there a consistent strategy (custom exception classes,
  central logging), or does every method handle errors differently?
- **Packages**: sensible split (runtime/design, core/extensions)? `requires` minimal?
  Versioning via `LIBSUFFIX`?
- **Third-party dependencies**: which libraries are used, are they maintained, does the
  licence fit the purpose, are there RTL equivalents?

**API stability and versioning** (especially for components and libraries)
- What is public interface, what is internal? Is that recognisable (`public`/`published` vs.
  `protected`/`private`, unit names like `*.Internal`, docs)? Everything that is `public`
  will be used by someone eventually.
- Incompatible changes against the last state (Git history, changelog, old review): removed
  or renamed properties/methods, changed event signatures, changed defaults, changed base
  classes, changed enum order (DFM stores names, but code often ordinals). Every such change
  without a changelog entry is a finding.
- Deprecation instead of removal: `deprecated 'Use X'` with a hint text, kept for one version,
  then removed. Check for `deprecated` markers without text or present for years.
- Version scheme (SemVer or similar) consistent across package version info, `LIBSUFFIX`,
  changelog and docs? Is the version set automatically on build or by hand?
- Event signatures: own types (`TMyChangeEvent`) instead of `TNotifyEvent` where parameters
  are needed - adding a parameter later breaks all handlers. Conversely: is a `Sender`
  parameter present?
- Streaming contracts: old DFMs must load (see component part in category 6).

**Tests and testability**
- Are there tests (DUnitX, DUnit)? Which units/classes are covered, which are not? Are they
  run during the build?

**Test quality - do the tests actually check anything?**
A test that is always green is worse than no test: it creates false confidence and does not
protect exactly those refactorings it is meant to protect in the roadmap. So do not just
count tests, read the tests of the affected units and check for these patterns:
- No `Assert` in the test; only `Assert.Pass`; asserts only in `Setup`/`TearDown`.
- Tautologies: `Assert.IsTrue(True)`, `Assert.AreEqual(X, X)`, expected value computed with
  the same code that is being tested.
- Only checking that no error occurs (`Assert.WillNotRaise` as the only check) or that an
  object was created (`Assert.IsNotNull`), not the result.
- Asserts inside `try/except` whose exception is swallowed.
- Expected exceptions without `Assert.WillRaise` or with too broad a class (`Exception`
  instead of the concrete class).
- Tests that only check the mock, not the behaviour of the class under test.
- Disabled tests (`[Ignore]`, commented-out test methods, missing `[Test]` attribute, test
  class not registered via `TDUnitX.RegisterTestFixture`).
- Dependence on order, time of day, randomness, file system or network (flaky tests).
- Leak checking: is a leak monitor linked in (e.g. `DUnitX.MemoryLeakMonitor.FastMM4` or
  `FastMM5`)? Without one every test passes every leak check - report this if the project
  relies on tests for leak protection.

**Mutation probe** (only on suspicion and only with a clean working tree): for a suspicious
test, make a targeted change in the code under test (invert a condition, change a return
value, comment out a line), build and run the tests, revert the change immediately. If the
test stays green, it is demonstrably ineffective. Check `git status` first - with
uncommitted changes do not run the probe, report as "assumption" only. Always revert with
`git checkout -- <file>` and verify the revert (`git status`). Without a repository or
without the ability to build, the probe is skipped; this is listed in the appendix under
"not checked".

Verdict per checked test: **effective** / **weak** (checks only parts of the result) /
**ineffective** (confidence "assumption" or "mutation-proven"). An ineffective test for
critical logic is severity High, otherwise Medium. Test findings go under prefix A.

**Testability**
- Can logic be called without a running form and without a database? Are dependencies passed
  in (constructor/interface) or fetched globally?
- Which of the findings could be secured with a test **before** refactoring? Plan these tests
  in the roadmap as the first step before risky changes.
- For components: is there a demo/test project covering all properties and events? Can
  painting be tested without the designer (offscreen bitmap)?

Always back architecture findings with a diagram or dependency table in the report (ASCII or
Mermaid is enough). A sentence like "the architecture is messy" without evidence is
worthless.

### 10. Project, version control and deployment (prefix B)

Everything that is not in the Pascal code but decides whether others (or you in a year) can
build, install and maintain the project.

**Project configuration**
- Debug/Release cleanly separated: range/overflow/IO checking and assertions on in Debug,
  optimisation in Release; no debug paths in the Release configuration.
- Warnings: which are switched off and why? A global `{$WARN SYMBOL_DEPRECATED OFF}` is a
  finding. Prefer promoting important warnings to errors individually by name over a blanket
  "warnings as errors".
- Platforms (Win32/Win64) and configurations that diverge (different search paths, defines,
  output directories) - compare `.dproj` in both.
- Search paths: absolute paths, paths to other machines/drives, paths into the Delphi
  installation, order dependencies.
- Version info: set, incremented automatically, consistent with the changelog?
- Defines (`{$DEFINE}` / project defines): documented, still in use?

**Version control**
- `.gitignore` complete for Delphi: `*.dcu`, `*.local`, `*.identcache`, `*.stat`,
  `*.tvsconfig`, `__history/`, `__recovery/`, `Win32/`, `Win64/`, `*.exe`, `*.bpl`,
  `*.dcp`, `*.res` (only if generated), `*.~*`. Committed build artefacts are a finding.
- DFM format: text, not binary (binary DFMs start with `TPF0`). Binary DFMs cannot be diffed
  or merged.
- `.dproj` noise: does the IDE change lines on every open (order, local paths)? Then point to
  `.gitattributes`/merge strategy or `.dproj` hygiene.
- Line endings (`CRLF` consistent, `.gitattributes`), file encoding (UTF-8 with BOM for units
  with non-ASCII characters, otherwise the compiler may misinterpret them).
- Large binary files in the repository (images, test data, installers) without LFS.
- Commit history (only if accessible): huge commits ("various changes"), mixed formatting and
  logic changes, missing traceability.

**Installation and deployment** (components and packages)
- Can the package be installed on a fresh machine? Check: `requires` order and completeness,
  BPL/DCP output paths (default or project-specific?), required IDE search path entries,
  design/runtime separation, `LIBSUFFIX` conflicts with older versions of the same package.
- Is there an installation guide or script (project group in the right order, registry
  entries for known packages, search paths)? Does it match the current state?
- Uninstall/update: old BPLs with the same name, known-packages entries pointing to deleted
  files that disturb the IDE on start.
- Runtime deployment: are applications built with runtime packages (then BPLs must be
  shipped) or statically? Is that a deliberate decision?
- Runtime dependencies (dbExpress driver DLLs, `midas.dll`, third-party DLLs): documented,
  versions fixed, included in the installer?
- Demo project: does it build against the installed package, not against local sources with
  absolute paths?

### 11. Documentation (prefix K)

- **XML doc comments** (`/// <summary>`) on public and published elements, especially for
  components: properties, events, methods. Delphi shows these in Help Insight - for
  components used by third parties this is mandatory.
- **Unit header**: purpose of the unit, dependencies, usage example if useful.
- **Comments explaining the why** vs. comments repeating the code (`// increment counter`
  above `Inc(I)`). The latter are noise and are named as such.
- **Outdated comments**: comment describes behaviour the code no longer has. Watch for this
  actively while reading.
- **Commented-out code**: belongs in version control, not in the file.
- **TODO/FIXME/HACK**: collect, count, highlight the oldest or most dangerous. Also check
  `HACK` and `workaround` comments in category 7.
- **README / doc files**: is there an installation guide for packages, an overview of the
  components, examples, a changelog? For a component package a list "component - purpose -
  key properties" is the minimum. Does the documentation match the code (property names,
  defaults, events)?
- **Changelog**: present, maintained, marking incompatible changes?
- **Naming is documentation**: methods whose name does not say what they do (`DoIt`,
  `Process2`, `Temp`), unexplained abbreviations, inconsistent prefixes (`F`, `A`, `L` for
  fields/arguments/locals - check against `atlas://conventions`).

### 12. Improvement proposals with concept

This is the part the user actually wants the review for. From the findings of categories
1-11 pick the **three to seven most effective measures** and work each out as a small
concept. Do not inflate every finding into a proposal - better a few proposals that are
really thought through. If W findings cluster around the same cause, fixing that cause is
almost always one of the proposals. If an overengineering finding exists, the simplification
usually comes first.

Each concept contains:

1. **Goal** - which problem is solved, how do you recognise success?
2. **Current state** - short, with reference to the findings (numbers).
3. **Target state** - what does the code/structure look like afterwards? With a code sketch in
   Object Pascal (interface declaration, class skeleton, example call). Check the sketch with
   Atlas `check_code` if available, so it is at least syntactically correct and follows the
   project rules - a proposal that does not compile loses trust.
4. **Safety net** - which tests should be written first so the change does not break anything
   unnoticed. If existing tests for this area were rated weak or ineffective, fix them first.
5. **Steps** - numbered, individually doable steps in a sensible order, so the project
   compiles and runs after each step. Propose renames as `rename_symbol` calls (Atlas then
   also changes DFMs and handlers).
6. **Effort** - roughly in hours or S/M/L, with reasoning.
7. **Risks and side effects** - what can break, what must be retested, which DFMs are
   affected, does the streaming format or a component's public API change (backward
   compatibility, changelog entry, deprecation phase), are there effects on 64-bit or DPI.
   When removing workarounds: which symptom could reappear, and how would you notice?
8. **Alternatives** - at least one, with the reason why the main proposal is preferred.

Sort proposals by benefit/effort and give a **recommended roadmap** (what first, what can
wait, what should be done together).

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
   (`CODE-REVIEW-2026-11-11.md`) or, if the user wants, replace `CODE-REVIEW.md` and keep the
   old one as `CODE-REVIEW-<old date>.md`. Note the reviewed commit hash in the report header
   so the next delta review knows its baseline.

---

## Context-dependent weighting

| Kind of code | Check especially strictly | Be more lenient with |
|---|---|---|
| Custom component / package (VCL or FMX) | Streaming (`default`, `Loaded`, `Notification`, `DefineProperties`), design-time behaviour, `protected` API, **API stability and changelog**, XML doc, **installability**, paint performance, **DPI/scaling and styles**, GDI handles [VCL], painting workarounds | Global state in the demo project; "dead" code that is public API; extension points not used in the project |
| FMX / cross-platform application | Platform-specific code without `{$IFDEF}`, layouts and scaling, styles, UI thread blocking, mobile lifecycle and permissions, per-platform testing | Windows-only polish |
| Server, service, web back end | Shared state between requests, connection pooling, timeouts, input validation and injection, error responses without internal details, logging, graceful shutdown, service start/stop behaviour | UI topics (none) |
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

Findings that are pure taste and do not violate `atlas://conventions` are clearly marked as
"style question" or left out.

---

## Report template

Always use this structure (Full and Delta). Sections without findings are not deleted but
filled briefly with the check result. The file is written in the user's language, in full
sentences, not bullet fragments - the user should be able to read it without asking back,
forward it, and still understand it weeks later.

```markdown
# Code Review: <project/unit name>

Date: <date> · Commit: <hash> · Scope: <n units, m lines> · Delphi <version> / <VCL | FMX | no UI> · Platform(s): <Win32/Win64/macOS/iOS/Android/Linux64>
Tools: <Atlas (atlas MCP) + file tools | file tools only> · Second check: <yes/no>
Kind: <Full review | Delta review against <file from date>>

## 1. Summary

Three to six paragraphs: overall impression, maturity, the most important strengths (honest,
not as a phrase), the three to five biggest problems, and the core recommendation.
Then a table: findings by severity (Critical/High/Medium/Low) per category.
If W findings exist: a separate paragraph "Symptom patching" with count and the most
important suspected causes. If an overengineering finding suggests a much simpler solution,
mention it here.

## 2. Changes since the last review   (delta mode only)

Impact analysis, status table of old findings, new findings, metrics trend (from
CODE-REVIEW-METRICS.csv), roadmap adherence, incompatible API changes.

## 3. Project overview and metrics

Table of units (name, lines, types, methods, uses count, fan-in, fan-out, diagnostic
findings). Top 10 methods by length and complexity. Hotspot table (unit, changes,
complexity, hotspot rank) and notable change coupling, if a repository exists. Dependency
diagram (ASCII or Mermaid). Short description of the recognised architecture as it *is*.
Project configuration and repository state in brief (details in 4.10).

## 4. Findings

### 4.1 Correctness and robustness (F)   - incl. configuration, external calls, security
### 4.2 Performance (P)
### 4.3 Thread safety (T)
### 4.4 Resources (R)
### 4.5 Platform, DPI and compatibility (X)
### 4.6 Code smells (S)   - incl. overengineering, error messages and dead code
### 4.7 Symptom patching (W)
### 4.8 Duplicates (D)
### 4.9 Architecture, API, tests and test quality (A)
### 4.10 Project, version control and deployment (B)
### 4.11 Documentation (K)

Each finding in this form:

#### P-01 · <title> · Severity: High · Effort: S
**Location:** `UnitName.pas`, lines 120-145, `TMyClass.DoSomething`
**Observation:** What is there, what happens because of it. With a short code excerpt (max ~15 lines).
**Why this is a problem:** Concrete effect (leak, time, maintenance, risk). If from Atlas:
name the rule.
**Recommendation:** Concrete change, if needed as a before/after code excerpt.
**Confidence:** high / high, second-checked / medium / assumption: …

W findings additionally with:
**Suppressed symptom:** What would happen without this place?
**Suspected cause:** … (confidence, reasoning)
**How to verify the suspicion:** breakpoint / log / test / get_call_hierarchy …
**Fixing the cause:** …

Within each category sort by severity.

## 5. Improvement proposals with concept

### 5.1 <title of the proposal>  (benefit: high · effort: M)
Goal / current / target (with code sketch) / safety net through tests / steps / effort /
risks / alternatives

### 5.2 …

## 6. Recommended roadmap

Order of the proposals with reasoning; what now, what in the next release, what long-term.
Quick wins (all S findings that can be done within an hour) as a list. For risky changes:
the safety-net tests first - and if existing tests for that area were rated weak or
ineffective, fix those first.

## 7. What is good

Concretely named strengths with locations. Serves as orientation for what to keep, and is not
a consolation prize.

## 8. Appendix

- Full diagnostics list from Atlas / compiler (if long, only counted + top 20)
- Dead code inventory (symbol, unit, kind, note "probably API" where applicable)
- List of all TODO/FIXME/HACK with location
- Table of shared data and their protection (if threads occur)
- Third-party dependencies with version and licence (as far as recognisable)
- Test quality: table of checked tests (test, tested method, verdict effective / weak /
  ineffective, evidence: reading or mutation probe with the changed place)
- Result of the second check per checked finding (confirmed / different / not confirmed)
- Areas not checked and why (e.g. generated code, third-party libraries, no build, no
  repository, no second check possible)
```

---

## Attitude when writing

- **Concrete before general.** Every finding has unit and line. "There are too many global
  variables" is not a finding; "`GlobalSettings.pas` declares 14 global variables written
  from 9 units (see table)" is.
- **Effect before rule.** Not "violates clean code", but "causes an access violation when the
  linked component is deleted in the designer".
- **Cause before symptom.** Where a finding is only a plaster, say so - even if the place
  works and nobody wants to touch it.
- **Numbers before feeling.** Where a metric exists, name it (lines, complexity, fan-in,
  number of locations, change frequency).
- **Simple before clever.** Too much abstraction is as much a finding as too little; the
  simpler solution is named before the detail findings.
- **Respectful but direct.** Assume an experienced developer. No lectures on basics, no
  watering down of critical findings, no apologies.
- **No invented findings.** What could not be checked (missing units, no build info, no
  Atlas, no repository access) goes into the appendix under "not checked".
- **Respect Delphi idioms.** Do not force Java or C# patterns. A `TDataModule` is not an
  anti-pattern; `published` properties are not an encapsulation breach; owner-based freeing
  is a legitimate model.
- **Size of the file**: for a single unit typically 200-500 lines, for a project 500-1500
  lines. Rather detailed and complete than terse - the report is meant to be a complete,
  fully written document. Cover categories without findings briefly anyway. In pre-commit
  and single-finding mode the opposite applies: as short as possible.

---

## Chat reply after delivery

After handing over the file, in chat only:
- One paragraph overall impression.
- The three to five most important points as a short list with finding numbers.
- **Symptom patching separately:** all W findings as their own short list (number, location,
  suspected cause in half a sentence) - so they are visible directly, not buried in the
  report. If there are none, say so in one sentence.
- The first recommended measure.
- Note that `CODE-REVIEW-METRICS.csv` was updated (half a sentence).
- Offer to implement individual proposals directly (with Atlas: `apply_code_action`,
  `rename_symbol` with `dryRun`, then `check_code` and `get_diagnostics`).

Do not repeat the report in chat.

In **pre-commit mode** there is no file; the chat reply is the impact summary ("change
touches X units, Y of them without tests"), then the list of Critical and High findings with
locations and a one-sentence recommendation, W findings first, ending with one sentence
"ready to commit / not ready to commit, because …". In **single-finding mode** the findings
for that place with concrete before/after code.
