# Categories and guiding questions

Part of the `delphi-code-review` skill. Read this file in full before phase 2 of every
review, in every mode. Go through each category with its guiding questions.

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
- Methods, properties, fields, constants and types without use: with Atlas `find_unused_code`
  (or `find_references` with zero hits; for published properties and event handlers check
  DFMs first - `get_dfm_info`). Without Atlas: `Grep` for the identifier across all `.pas`, `.dfm` and `.fmx`.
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
still needed. With Atlas, `get_rationale` lists the `// WHY:` / `// HACK:` comments of a unit
or symbol: a workaround with such a reason (and an issue or ADR number) is documented, one
without is a W finding.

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
- **Dependency direction**: sketch a dependency graph with Atlas (`get_architecture` for
  subsystems, central units and cycles, `get_unit_dependencies` per unit; older versions
  `get_unit_outline` → `uses`, `find_references`) or `Grep`. Name cycles. Check whether low-level units (helpers,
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
value, comment out a line), build and run the tests, revert the change immediately. With
Atlas, `get_mutants` names suitable changes for a unit or routine, and `build_project` plus
`run_tests` build and run the tests; one mutant at a time, each reverted before the next. If the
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
  in the roadmap as the first step before risky changes. With Atlas, `suggest_test_cases`
  gives boundary cases of a routine in DUnitX `[TestCase]` form; name them in the safety net.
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
  components used by third parties this is mandatory. With Atlas, `get_doc_coverage` gives the
  share and the gaps ordered by references.
- **Unit header**: purpose of the unit, dependencies, usage example if useful.
- **Comments explaining the why** vs. comments repeating the code (`// increment counter`
  above `Inc(I)`). The latter are noise and are named as such.
- **Outdated comments**: comment describes behaviour the code no longer has. Watch for this
  actively while reading.
- **Commented-out code**: belongs in version control, not in the file.
- **TODO/FIXME/HACK**: collect (with Atlas `get_todos`), count, highlight the oldest or most
  dangerous. Also check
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
