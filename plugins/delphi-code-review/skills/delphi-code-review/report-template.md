# Report template and chat reply

Part of the `delphi-code-review` skill. Read this file before writing the report (phase 4)
and before the chat reply, in every mode.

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
