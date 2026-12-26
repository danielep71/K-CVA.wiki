# 🧪 Test Catalogue

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Catalogue](https://img.shields.io/badge/TestCatalogue-22_cases-2ea44f?style=flat-square)](Test-Catalogue)
[![Harness](https://img.shields.io/badge/Harness-12_cases_%C2%B7_27_assertions-0969da?style=flat-square)](Test-Catalogue)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [tests/README.md](https://github.com/danielep71/K-CVA/blob/main/tests/README.md), [docs/methodology/TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md) and the test modules in [`tests/modules/`](https://github.com/danielep71/K-CVA/tree/main/tests/modules) govern; where this page differs, the repository wins.

The tests of K-CVA: the **22 cases** of the prototype's TestCatalogue sheet,
run by `TEST_Prototype.RunPrototypeTests` against the real VBA facade; the
prototype's intake files and its Decimal reference script; the **VBA
harness** with its neutral example suite; the lookup evidence of #223; the
registered test-case format that future numerical cases must follow; and how
the build runs the catalogue. None of these tests validates a CVA
calculation: every expected value of the prototype comes from the
prototype's own reference script, whose independence is not certified.

**Status on 2026-12-26:** no version, tag or workbook has been released.
Milestone v0.2.0 *Prototype setup* closed on 2026-12-26: the prototype is in
the repository as delivered, and its workbook can be built, compared and
synchronised from a commit. The prototype stays **unvalidated**. The open
milestone is v0.3.0 *Workbook alignment*, which plans a FormulaTest sheet
next to TestCatalogue ([#276](https://github.com/danielep71/K-CVA/issues/276)).

---

## 🗺️ The test layers

| Layer | Where | Runs in | What a PASS shows | What it does not show |
| --- | --- | --- | --- | --- |
| **TestCatalogue** (22 cases) | `tests/modules/TEST_Prototype.bas`, sheet TestCatalogue | Excel, through the Run tests button or the build | The VBA engine returns the prototype's own expected values within 1E-06, and rejects the 12 invalid inputs with the input-error number | That those expected values are right: they are `illustrative` in the sense of [TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md#reference-classes) |
| **Sample portfolio** | `M_Main.RunCVA_Silent`, cell `Results!E10` | Excel, in the build | The demo portfolio gives 553,046.9653865349 within 1E-06 | Anything beyond that one figure |
| **Intake files** | `tests/fixtures/prototype/`, `tests/expected/prototype/` | Nowhere: kept as records | — | They are not registered fixtures and are never run |
| **VBA harness** (examples suite) | `tests/modules/TEST_Harness.bas`, `TEST_Examples.bas` | Excel, from the Immediate window | The harness itself works: assertions, tolerances, error values, completeness, cleanup | Any CVA formula: the suite contains none |
| **Lookup evidence** (#223) | `tests/modules/TEST_BACVALookups.bas`, `tools/Compare-KCVA-BACVALookups.ps1` | Excel, on a Windows host | The core of two commits gives bit-identical results and errors | That either result is correct |
| **Registered format** | `tests/fixtures/`, `tests/expected/`, gate `test-cases` | Python, in every repository check | The files follow the format | Any value: nothing is computed |

The static gates of `python tools/check_repository.py` build no workbook and
run no VBA; see [Validation Approach](Validation-Approach) for what each kind
of evidence is worth.

---

## 🏷️ The 22 catalogue cases

`TEST_Prototype.RunPrototypeTests` builds small input arrays in VBA and calls
`CVA_Functions.CVA_Calculate` directly, so the cases never read or change
the portfolio on the input sheets. Each result goes to the TestCatalogue
sheet: column F (*Actual VBA*) receives the returned own funds requirement
or `ERROR <number>`, column G (*Result*) `PASS` or `FAIL`. Cell G4 counts
the passes as `<n> / 22 PASS`.

### The base portfolio

Every case starts from these synthetic tables and changes one thing:

| Table | Rows |
| --- | --- |
| Counterparties | `BANK` (Bank A, FIN, CQS1_3); `TECH` (Technology B, TECH, CQS1_3) |
| Netting sets | `NS1`: BANK, EAD 10,000,000, maturity 3, IMM `N`, in scope `Y`; `NS2`: TECH, EAD 5,000,000, maturity 2, IMM `Y`, in scope `Y` |
| Single-name hedge | `H1`: BANK, reference FIN CQS1_3, maturity 3, notional 2,000,000, relationship `DIRECT`, eligible `Y` |
| Index hedge | `IDX1`: weighted maturity 4, full notional 1,000,000, eligible `Y` |
| Index constituents | `NAME1` FIN CQS1_3 weight 0.6; `NAME2` TECH CQS1_3 weight 0.4 |

`OneCP` and `OneNS` are the BANK counterparty and NS1 on their own. The
hedge's relationship is changed between cases in the order the module runs
them, so the hedge used by a case depends on the cases before it.

### Numerical cases

| Case | Row | Description | Inputs | Expected own funds requirement |
| --- | --- | --- | --- | --- |
| T01 | 7 | Single counterparty | `OneCP`, `OneNS`; no hedges | 646,712.966597946 |
| T02 | 8 | Two counterparties / IMM | Both counterparties and netting sets; NS2 has IMM `Y`, so its discount factor is 1 | 675,933.479943836 |
| T03 | 9 | Direct single-name hedge | T02 plus H1 with `DIRECT` (correlation 1) | 541,768.486384413 |
| T04 | 10 | Related-name hedge | H1 with `RELATED` (0.8) | 576,737.626095336 |
| T05 | 11 | Sector hedge | H1 with `SECTOR` (0.5) | 624,181.91889178 |
| T06 | 12 | Mixed index constituents | T02 plus IDX1 and its two constituents; no single-name hedge | 651,820.772324365 |
| T07 | 13 | Single-name and index hedges | T02 plus H1 `RELATED` and IDX1: the sample portfolio of the template | 553,046.965386535 |
| T08 | 14 | Two netting sets, one counterparty | T02 plus `NS3`: BANK, EAD 10,000,000, maturity 3, IMM `N`, in scope `Y` | 1,319,706.41127874 |
| T09 | 15 | Zero EAD | `OneCP`, `OneNS` with EAD 0 | 0 |
| T10 | 16 | Overhedge remains in variance | T02 plus H1 `DIRECT` with notional 20,000,000 | 1,027,288.08357717 |

The expected values are typed into `TEST_Prototype.bas` as literals with
15 significant digits; the sheet's *Expected* column shows the reference
script's full doubles, for example 646712.9665979459 for T01. The test
compares the literal, not the cell. The two differ by less than 1E-09.

T09 is an exact zero: with no exposure and no hedge, the unhedged formula
gives 0. T10 shows the prototype's treatment of an overhedge: the residual
`SCVA − SNH` of BANK turns negative and is **kept** inside the hedged
formula rather than floored, as [docs/methodology/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md)
states, which raises the requirement above the unhedged 675,933.48. The
step-by-step figures of T07 are on [Worked Example](Worked-Example).

### Invalid-input cases

Each must be **rejected**. The message is the one the core raises, quoted
from `src/core/CORE_BACVA.bas`; see [Troubleshooting](Troubleshooting) for
every message.

| Case | Row | Description | Change to the base | Message raised |
| --- | --- | --- | --- | --- |
| T11 | 17 | Missing EAD | NS1 EAD `Empty` | `EAD: number required.` |
| T12 | 18 | Negative EAD | NS1 EAD −1 | `EAD: negative value.` |
| T13 | 19 | Zero maturity | NS1 maturity 0 | `Netting-set maturity: positive value required.` |
| T14 | 20 | Duplicate netting-set ID | NS2 renamed `NS1` | `Duplicate identifier: NS1` |
| T15 | 21 | Orphan netting set | NS1 counterparty `UNKNOWN` | `Unknown identifier: UNKNOWN` |
| T16 | 22 | Unknown sector | BANK sector `UNKNOWN` | `Invalid sector code.` |
| T17 | 23 | Invalid constituent sum | NAME1 weight 0.5, so the weights sum to 0.9 | `Index constituent weights must sum to 1.` |
| T18 | 24 | Unconfirmed hedge eligibility | H1 (`DIRECT`, notional 20,000,000 after T10) with eligible `N` | `Hedge eligibility must be confirmed.` |
| T19 | 25 | Text EAD rejected | NS1 EAD the text `"10000000"` | `EAD: typed numeric value required.` |
| T20 | 26 | Orphan constituent | NAME1 index `UNKNOWN` | `Unknown identifier: UNKNOWN` |
| T21 | 27 | Duplicate constituent | NAME2 renamed `NAME1` in the same index | `Duplicate index constituent.` |
| T22 | 28 | Unconfirmed scope | NS1 in scope `N` | `Confirm Article 382 scope for every netting set.` |

### How a case passes

`CheckCase` in `TEST_Prototype.bas` decides each row:

| Expected | Outcome of the call | Result |
| --- | --- | --- |
| A number | Returns; `abs(actual − expected) ≤ 0.000001` | `PASS` |
| A number | Returns a value further away, or raises any error | `FAIL` (*Actual VBA* shows the value or `ERROR <number>`) |
| `INVALID INPUT` | Raises error number `vbObjectError + 2048` (−2147219456), the core's input-error number | `PASS` |
| `INVALID INPUT` | Raises any other number, or returns a value | `FAIL` |

So an invalid case passes only on the documented input error: a type
mismatch or another runtime error of the engine is a failure, not a
rejection. The tolerance is absolute, in currency units; there is no
relative term. The message text is not compared.

---

## 📄 The intake files

The port of #180 kept the prototype's own test files byte for byte. Both are
labelled **unvalidated** by a `README.md` beside them, and the
`prototype-layout` gate (`tools/check_prototype.py`) fails if their bytes
differ from the [original archive](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/K-CVA-Prototype.zip).

| File | Holds |
| --- | --- |
| [`tests/fixtures/prototype/cases.json`](https://github.com/danielep71/K-CVA/blob/main/tests/fixtures/prototype/cases.json) | A list of 22 objects, each with only `case` (the description) and `expected` (the number, or `INVALID INPUT`), in catalogue order. It holds no inputs: those exist only in `TEST_Prototype.bas` and in the reference script |
| [`tests/expected/prototype/expected.json`](https://github.com/danielep71/K-CVA/blob/main/tests/expected/prototype/expected.json) | The ten numerical expectations as written by the reference script: a map from description to value, for example `"Single-name and index hedges": 553046.9653865349` |

They are deliberately in `prototype/` subfolders, apart from the registered
fixtures, and never regenerated or repaired. A corrected or new case belongs
in `tests/fixtures/` under the [registered format](#-registered-fixture-format).

### The Decimal reference

[`tests/derivations/prototype_reference.py`](https://github.com/danielep71/K-CVA/blob/main/tests/derivations/prototype_reference.py)
computes the ten numerical values with Python's `Decimal` at **50 digits**.
It re-states the method in its own way:

- the discount factor `(1 − e^(−0.05 M)) / (0.05 M)`, exponential and exact;
- the aggregation as a **pairwise covariance**, `Σx² + 2ρ² Σ_{i<j} x_i x_j`,
  instead of the engine's systematic and idiosyncratic split
  `(ρ Σx)² + (1 − ρ²) Σx²`. The two are algebraically equal, so a mistake
  in one form would show against the other;
- the hedged term as the quadratic form of the residuals, minus
  `2ρ Σresidual × IH`, plus `IH²` and the HMA sum, then
  `0.25 × U + 0.65 × 0.75 × sqrt(…)`.

It writes `tests/expected/prototype/expected.json`. Running it therefore
changes a file the gate protects: restore it with `git checkout`. Its
independence from the VBA is **not certified** by the port
([porting record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md)):
the same author wrote both, and no published or external figure was used.

---

## 🧰 The VBA harness

The deterministic regression scaffold of #10. `TEST_Harness` runs one suite
at a time: a suite calls `BeginRun` with its name and its expected case and
assertion counts, `BeginCase` for each case, its assertions, and `EndRun`.
Each case has its own error handler that calls `RecordCaseError`, so one
failing case does not stop the others.

| Assertion | Passes when |
| --- | --- |
| `AssertEqualDouble` | `Actual = Expected` exactly; only for results exact in binary |
| `AssertNear` | The difference is at most `max(absolute, relative × abs(Expected))`, both stated |
| `AssertEqualText` | The texts are equal, compared binary |
| `AssertTrue` | The condition the suite evaluated is true |
| `AssertErrorValue` | The value is the given worksheet error, such as `#VALUE!` |
| `AssertRaised` | The `Err.Number` captured after the call is the expected one (0: nothing raised) |

A run passes only when every assertion passed, no unexpected error occurred,
**exactly** the expected cases and assertions ran, and Excel's
`Calculation`, `DisplayAlerts`, `EnableEvents` and `ScreenUpdating` are as
they were at the start. A skipped or extra case makes the run `INCOMPLETE`,
which is a failure.

### The example suite

`TEST_Examples` (suite `examples`) has **12 cases and 27 assertions** and no
CVA formula. It tests the harness and the cleanup pattern of
[VBA_HOUSE_STYLE.md](https://github.com/danielep71/K-CVA/blob/main/docs/VBA_HOUSE_STYLE.md#operation-and-cleanup-outcomes):

| Case | Exercises |
| --- | --- |
| `exact-double`, `tolerance-absolute`, `tolerance-relative`, `text-exact`, `error-value`, `raised-error` | Each assertion kind |
| `cleanup-restores-state` | A successful operation that restores Excel's state |
| `cleanup-keeps-primary-error` | A primary failure with a failed cleanup: the first error is kept |
| `cleanup-partial-capture` | A capture of the settings that fails part-way |
| `cleanup-change-failure` | A change that fails after its restoration was registered |
| `cleanup-each-restoration-failure` | Each restoration failing on its own |
| `cleanup-only-failure` | A failure in the cleanup alone |

In a development workbook, open the Immediate window (**Ctrl+G**) and type:

```text
TEST_Examples.RunExampleTests
```

A passing run ends with:

```text
RESULT=PASS; suite=examples; operation=PASS; completeness=COMPLETE; cases=12; assertions=27; failures=0; cleanup=PASS; recovery=NONE
```

Two more entry points show the failure paths and are expected to fail:

| Entry point | Expected end |
| --- | --- |
| `TEST_Examples.RunExampleTestsWithInjectedFailure` | `RESULT=FAIL`, `operation=FAIL`, `completeness=COMPLETE`, `failures=1` |
| `TEST_Examples.RunExampleTestsWithSkippedCase` | `RESULT=FAIL`, `operation=PASS`, `completeness=INCOMPLETE`, `cases=11`, `assertions=25`, `failures=1` |

Both then raise *Suite examples did not pass*. `TEST_Harness.SaveLog
"<folder>\examples.log"` keeps the whole log, which the Immediate window
truncates to its last 200 lines. A run that stopped half way leaves
`recovery=REQUIRED` and the next one is refused until
`TEST_Harness.ResetTests`. `TEST_Examples.SaveExampleEvidence "<folder>"`
runs all three and saves `examples.log`, `injected.log` and `skipped.log`
for an Excel-run record ([Validation Approach](Validation-Approach)).

The log has one `KEY=value` record per line: `RUN` and `ENVIRONMENT` first,
then `CASE`, `ASSERT`, `ERROR` and `FAILURE`, and the summary records
`CASES`, `ASSERTIONS`, `FAILURES`, `PRIMARY_FAILURE`, `CLEANUP`, `RECOVERY`
and `RESULT`, always last. The full format is in
[tests/README.md › Log format](https://github.com/danielep71/K-CVA/blob/main/tests/README.md#log-format).
Without Excel, `tools/test_vba_harness.py` checks what the source can show:
the counts equal the cases and assertions, each case runs once with a unique
identifier, and every documented record is written.

The harness and `TEST_Examples` are **not** part of the prototype workbook:
the build imports only the components that
[`tools/vba-projects.json`](https://github.com/danielep71/K-CVA/blob/main/tools/vba-projects.json)
lists, which include `TEST_Prototype` but not the harness.

---

## 🔍 Identifier lookups (#223)

[#223](https://github.com/danielep71/K-CVA/issues/223) changed how
`CORE_BACVA.Calculate` finds and checks identifiers: each table is sorted
once with `StrComp` in text mode and searched by bisection, instead of being
scanned row by row, and tables are passed `ByRef`. No formula changed, so
results and errors must stay exactly the same.

A first version used a text-mode `Scripting.Dictionary`. Its run on
2026-12-19 (Excel 16.0.20527.20194, locale it-IT) found that the dictionary
tells apart identifiers that `StrComp` equates: full-width letters, a soft
hyphen, the ligature fi, hiragana against katakana. Sorting with `StrComp`
keeps the prototype's equality by construction.

`TEST_BACVALookups` records the evidence and
`tools/Compare-KCVA-BACVALookups.ps1` runs it against the core of two
commits:

```text
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Compare-KCVA-BACVALookups.ps1 -Before <commit>
```

- The script reads `CORE_BACVA.bas` at `-Before` and at `-After` (default
  `HEAD`), and `TEST_BACVALookups.bas` at `-After`, and imports each pair
  into its own blank workbook, so the same cases run against both cores.
- The results file holds the `TEST_Prototype` cases, the identifier cases of
  #223 and a generated large case (1,000 counterparties, 10,000 netting
  sets, 2,000 single-name hedges, 100 indices of 10 constituents). A Double
  is written as the hexadecimal of its 8 bytes and a String with every
  non-printable-ASCII character escaped, so equal files mean bit-identical
  results and identical error numbers, sources and texts.
- The large case is timed `-Repetitions` times per side (default 3).
- Everything goes to `test-results/bacva-lookups-<before7>-<after7>/` with
  `summary.txt`: verdict, first differing line, timings, Windows locale and
  Excel build.

Exit code 0 when the results are identical, 1 when they differ, 3 when the
run did not finish. It needs Excel and cannot run in CI.

---

## 📐 Registered fixture format

[TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md)
defines how K-CVA's own numerical cases are written. Today the only
registered case is `illustrative-format-example`, which shows the format and
holds no regulatory value. The real input and output fields are fixed with
the input and output contract once decisions M4 to M7 are taken.

| | Intake format (`prototype/`) | Registered format |
| --- | --- | --- |
| Files | One `cases.json` and one `expected.json` for all cases | `tests/fixtures/<case-id>.json` and `tests/expected/<case-id>.<regime>.json` per case; the only regime is `crr` |
| Inputs | None in the file | Counterparties, netting sets and hedges, every quantity in an `inputs` object with a unit suffix (`_amount`, `_rate`, `_years`, `_flag`, `_code` …) |
| Envelope | None | `schema_version`, `kind`, `id`, `synthetic: true`, `description`, `category`, `approach` (`ba_cva_reduced` or `ba_cva_full`), `calculation_currency_code`, `valuation_date` |
| Expected values | Bare numbers | Each output with `quantity`, scope, `rule` (`CRR.<article>[.<paragraph>]`), `value`, `unit`, `tolerance` and a `reference` with its class |
| Tolerance | 1E-06 absolute, in `TEST_Prototype` | `|a − e| ≤ max(absolute, relative × |e|)`, both stated: `1e-6` currency units and `1e-9` relative for full-precision values; half a printed unit for a rounded published figure |
| Categories | Not declared | `nominal`, `boundary` or `invalid`; an invalid case expects a `_status` text output |
| Date | None | `valuation_date` must fall within the [version applicability](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#version-applicability) table: from 2025-01-01 |
| Checked by | `prototype-layout` (bytes only) | `test-cases` (`tools/check_test_cases.py`) |

### Reference classes

| Class | Meaning |
| --- | --- |
| `published` | Printed in a registered source, with an exact locator |
| `independent` | Computed by an external implementation by another author, registered with an ID starting `IMPL-` |
| `illustrative` | Shows the format or a behaviour; **not** a validated CVA figure. A value derived within the project, even by a script under `tests/derivations/`, stays `illustrative` |

Only `published` and `independent` values count towards validation. A rule
is **validated** only when at least one such case passes for it, and each
implemented rule also needs a `boundary` case and each input domain an
`invalid` case. No source with a published BA-CVA example and no `IMPL-`
implementation is registered yet, so no rule can be validated today.

---

## 🏗️ How the build runs the cases

`tools\Build-CVA.cmd` imports `TEST_Prototype` with the other components of
the prototype configuration and, after compiling and checking the README
buttons, runs two checks kept from the prototype:

| Step | What it does | Fails when |
| --- | --- | --- |
| `prototype-assertions` | Runs `TEST_Prototype.RunPrototypeTests` and reads TestCatalogue rows 7 to 28 | Any row is not `PASS`; the error names the rows |
| `demo` | Runs `M_Main.RunCVA_Silent` on the sample portfolio and reads `Results!E10` | `RunCVA_Silent` does not return `OK`, or the result differs from 553046.9653865349 by more than 0.000001 |

A failed check fails the build: the workbook is closed without saving and
deleted, and the record names the step. The record lists the checks apart
from the build steps (`prototype_checks`, with a line such as
`22/22 TestCatalogue rows PASS`), and `tools/check_build_evidence.py` checks
it against the commit. The script describes them as smoke checks of the
prototype, not numerical validation or certification. See
[Building and Synchronising](Building-and-Synchronising).

In a built workbook, the **Run tests** button on README runs the same 22
cases at any time; until then TestCatalogue shows `NOT RUN` in every row.

---

## ➕ Adding a case

- A new numerical case goes in the **registered format**, not into
  `cases.json`. Until the input and output contract exists, only an
  `illustrative-` case can be added, and its keys may start with
  `illustrative_`.
- Its expected value comes from a published example, a registered external
  implementation or a separate derivation, never from the code under test
  ([CONTRIBUTING.md](https://github.com/danielep71/K-CVA/blob/main/CONTRIBUTING.md#source-and-validation)).
- Data is synthetic: never real counterparties, portfolios, exposures,
  ratings or market data.
- `python tools/check_repository.py` (gate `test-cases`) must pass. Running
  the case in Excel belongs to a VBA suite; the case runner for registered
  fixtures arrives with the calculation.

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what a PASS does and does not show
- [Worked Example](Worked-Example) — the sample portfolio, step by step
- [Building and Synchronising](Building-and-Synchronising) — the build that runs the catalogue
- [Troubleshooting](Troubleshooting) — every input-error message
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
