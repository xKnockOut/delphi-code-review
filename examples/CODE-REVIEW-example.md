# Code Review: InvoiceExport.pas (example, shortened)

Date: 2026-11-11 · Commit: 3f2a9c1 · Scope: 1 unit, 640 lines · Delphi 12 / VCL · Platform(s): Win32, Win64
Tools: file tools only · Second check: yes
Kind: Full review

> This is a fictional, shortened example to show the structure. A real report covers every
> category and is considerably longer.

## 1. Summary

The unit exports invoices from a dbExpress dataset to CSV. The logic is easy to follow and
the SQL is consistently parameterised. The main risks are a leaked `TStringList` on the error
path, a `ProcessMessages` call that hides a UI-blocking design, and a test suite that looks
complete but does not actually verify the exported content.

| Category | Critical | High | Medium | Low |
|---|---|---|---|---|
| F Correctness | 0 | 1 | 0 | 0 |
| R Resources | 1 | 0 | 0 | 0 |
| W Symptom patching | 0 | 1 | 0 | 0 |
| A Architecture/tests | 0 | 1 | 1 | 0 |

**Symptom patching:** one finding (W-01). Suspected cause: the export runs synchronously in
the main thread.

## 3. Project overview and metrics

| Unit | Lines | Methods | Max. complexity | Changes (12 months) | Hotspot rank |
|---|---|---|---|---|---|
| InvoiceExport.pas | 640 | 14 | 19 (`TInvoiceExporter.Run`) | 23 | 1 |

## 4. Findings

### 4.4 Resources (R)

#### R-01 · TStringList leaks when the query fails · Severity: Critical · Effort: S
**Location:** `InvoiceExport.pas`, lines 88-104, `TInvoiceExporter.Run`
**Observation:**
```pascal
Lines := TStringList.Create;
Query.Open;            // may raise
try
  ...
finally
  Lines.Free;
end;
```
**Why this is a problem:** if `Query.Open` raises, the `try` has not started yet and `Lines`
is never freed - one leak per failed export.
**Recommendation:** move `Query.Open` inside the `try`, or create `Lines` directly before
`try`.
**Confidence:** high, second-checked

### 4.7 Symptom patching (W)

#### W-01 · ProcessMessages inside the export loop · Severity: High · Effort: M
**Location:** `InvoiceExport.pas`, line 131
**Suppressed symptom:** without it the window freezes ("not responding") during large exports.
**Suspected cause:** the export runs synchronously in the main thread (confidence: high).
**How to verify the suspicion:** remove the call and export 50,000 rows; the UI freezes.
**Fixing the cause:** run the export in a `TTask`, report progress via `TThread.Queue`,
support cancellation via a flag checked per row.

### 4.9 Architecture, API, tests and test quality (A)

#### A-01 · Export test is ineffective · Severity: High · Effort: S
**Location:** `Tests/InvoiceExportTests.pas`, `TestExportWritesFile`
**Observation:** the test only checks `Assert.IsTrue(FileExists(FileName))`.
**Why this is a problem:** mutation probe - inverting the decimal separator logic in
`FormatAmount` left the test green. The test protects nothing that matters.
**Recommendation:** compare the file content against an expected CSV for two invoices,
including a negative amount and a value with a decimal fraction.
**Confidence:** high (mutation-proven)

## 5. Improvement proposals with concept

### 5.1 Move the export into a background task (benefit: high · effort: M)
Goal / current (W-01) / target with code sketch / safety net: fix A-01 first / steps /
effort / risks / alternatives …

## 6. Recommended roadmap

1. Quick win: R-01 (10 minutes).
2. Fix the test A-01 so it checks content.
3. Then proposal 5.1, which also removes W-01.

## 7. What is good

All SQL uses parameters (`ParamByName`), and `TField` references are fetched once before the
loop (lines 110-114).

## 8. Appendix

Not checked: no Atlas available, no build information.
