# 📤 Outputs and Checks

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Outputs](https://img.shields.io/badge/Outputs-Results_%C2%B7_4_calculation_sheets_%C2%B7_Checks-217346?style=flat-square)](#-results)
[![Errors](https://img.shields.io/badge/Errors-vbObjectError_%2B2048_%2F_%2B2049-0969da?style=flat-square)](#-error-numbers)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/contracts/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) and [`src/workbook/M_Main.bas`](https://github.com/danielep71/K-CVA/blob/main/src/workbook/M_Main.bas) govern; where this page differs, the repository wins.

This page describes everything a run writes: the portfolio figures and status
line on Results, the intermediate values on the four calculation sheets, the
message on Checks, the error numbers, and when the outputs are cleared. Every
column is tied to the quantity of Article 384 it holds; the formulas
themselves are explained on [BA-CVA Overview](BA-CVA-Overview).

**Status on 2026-12-26:** no version, tag or workbook has been released;
v0.2.0 closed on 2026-12-26. The outputs are the prototype's, kept as
delivered and **unvalidated**: a figure on Results is the prototype's result
for the inputs, not a validated own funds requirement. Milestone v0.3.0 will
restyle these sheets and add Dashboard, Reports, history and reconciliation
sheets ([Workbook Guide](Workbook-Guide#-planned-layout-v030)).

---

## 🧭 What a run writes

| Command | Results `E7:E12` | Calculation sheets | Checks | `Results!C4` |
| --- | --- | --- | --- | --- |
| **Run CVA**, success | Written | Written | `INFO` line | `CALCULATED - prototype. Review Checks and calculation detail.` |
| **Validate inputs**, success | Blank | Blank | `INFO` line | `VALIDATED - press Run CVA to write results.` |
| Either, failure | Blank | Blank | `ERROR` line | `FAILED - no capital result. See Checks.` |
| **Clear outputs**, or an input edit | Blank | Blank | Blank | `NOT RUN - inputs may have changed.` |

Validate inputs runs the complete calculation, then discards it: a set of
inputs that validates is one that Run CVA calculates. Both commands start by
clearing every output, so no figure from an earlier run survives a later one.

---

## 📊 Results

| Cell | Label | Source (`CVA_Calculate` element) | Format |
| --- | --- | --- | --- |
| `E7` | Unhedged BA-CVA | 4 — `U` = DS × √[(ρ·ΣSCVA)² + (1 − ρ²)·ΣSCVA²] | `#,##0.00;(#,##0.00);"-"` |
| `E8` | Hedged component before DS | 5 — `H` = √[(ρ·Σ(SCVA − SNH) − IH)² + (1 − ρ²)·Σ(SCVA − SNH)² + ΣHMA] | same |
| `E9` | Index hedge offset IH | 7 — `IH` = Σ RW(index) × M × N × DF | same |
| `E10` | BA-CVA own funds requirement | 6 — `U` with no eligible hedge; otherwise β·U + DS·(1 − β)·H | same |
| `E11` | Reporting currency | `Params!E8` | — |
| `E12` | Calculated at | `Now` at the end of the run | `yyyy-mm-dd hh:mm:ss` |

- **Units.** `E7`, `E8`, `E9` and `E10` are amounts in the reporting currency,
  unscaled. `E8` is shown **before** DS: the requirement applies DS × (1 − β)
  to it, and DS is not applied a second time to `U`.
- **Which formula.** With no row on SingleNameHedges and none on IndexHedges,
  `E10` equals `E7` (the reduced BA-CVA of Article 384(1)(b) and (3)). With
  one or more eligible hedge rows, `E10` is the full BA-CVA of
  Article 384(1)(a) and (2). `E8` and `E9` are written in both cases; without
  hedges `E9` is 0 and `E8` is the hedged formula with no hedge, which the
  requirement does not use.
- **Rounding.** Nothing is rounded: the cells hold the full `Double` values;
  the format only displays two decimals.

Sample portfolio: `E7` 675,933.479943836, `E8` 787,822.759796053,
`E9` 96,435.2393625137, `E10` **553,046.965386535** EUR
([Worked Example](Worked-Example)).

---

## 🧮 The calculation sheets

`M_Main.WriteDetail` writes each detail array from `C7`, one row per input
record in input order, under the header in row 6. All cells are Aptos 10 with
the format `#,##0.00;(#,##0.00);-`, except where the tables below say
otherwise; the first column is text (`@`), and on CounterpartyCalc,
NettingSetCalc and HedgeCalc the second column too. An empty optional table
writes nothing: with no single-name hedges HedgeCalc stays blank, with no
index hedges IndexCalc stays blank.

### CounterpartyCalc — one row per counterparty

| Column | Header | Content | Format |
| --- | --- | --- | --- |
| C | CounterpartyID | As entered, trimmed | Text |
| D | Name | As entered, trimmed | Text |
| E | RW | Table 1 risk weight of the counterparty | `0.00%` |
| F | SCVA | Σ over its netting sets of RW × M × EAD × DF / α | Amount |
| G | SNH | Σ over its single-name hedges of r × RW(h) × M(h) × N(h) × DF(h) | Amount |
| H | HMA (ccy squared) | Σ over its single-name hedges of (1 − r²) × (RW(h) × M(h) × N(h) × DF(h))² | Amount |
| I | Residual | SCVA − SNH | Amount |

- **HMA is in currency squared**: it enters `H` under the square root, so it is
  not comparable with the other columns.
- **Negative residuals are kept.** An overhedged counterparty (SNH > SCVA)
  shows a negative residual and contributes it, unfloored, to `H`.
- With no single-name hedge on a counterparty, SNH and HMA are 0 and the
  residual equals SCVA.

### NettingSetCalc — one row per netting set

| Column | Header | Content | Format |
| --- | --- | --- | --- |
| C | NettingSetID | As entered | Text |
| D | CounterpartyID | As entered | Text |
| E | EAD | Supplied EAD | Amount |
| F | Maturity | Supplied effective maturity, years | Amount (two decimals shown) |
| G | DF | 1 if IMM = `Y`; otherwise (1 − e^(−0.05·M)) / (0.05·M) | `0.000000` |
| H | RW | Risk weight of its counterparty | `0.00%` |
| I | SCVA contribution | RW × M × EAD × DF / 1.4 | Amount |

The SCVA contributions of a counterparty's netting sets add up to its SCVA on
CounterpartyCalc: SCVA is aggregated by counterparty **before** the portfolio
aggregation, as the sheet's description says.

### HedgeCalc — one row per single-name hedge

| Column | Header | Content | Format |
| --- | --- | --- | --- |
| C | HedgeID | As entered | Text |
| D | CounterpartyID | The counterparty hedged | Text |
| E | RW | Table 1 risk weight of the reference name | `0.00%` |
| F | Correlation | r: 1 (`DIRECT`), 0.8 (`RELATED`), 0.5 (`SECTOR`) | `0.00%` |
| G | DF | (1 − e^(−0.05·M)) / (0.05·M) of the hedge's maturity | `0.000000` |
| H | SNH contribution | r × RW × M × N × DF | Amount |
| I | HMA contribution | (1 − r²) × (RW × M × N × DF)² | Amount (currency squared) |

A hedge always uses the discount formula: the IMM flag belongs to netting sets
only.

### IndexCalc — one row per index hedge

| Column | Header | Content | Format |
| --- | --- | --- | --- |
| C | IndexID | As entered | Text |
| D | Maturity | Weighted maturity as entered | Amount |
| E | Notional | Full notional as entered | Amount |
| F | RW | 0.7 × Σ(weight × Table 1 RW of each constituent) | `0.00%` |
| G | DF | (1 − e^(−0.05·M)) / (0.05·M) | `0.000000` |
| H | IH contribution | RW × M × N × DF | Amount |

The RW column already includes the 0.7 multiplier. `Results!E9` is the sum of
column H.

---

## ✅ Checks

The prototype reports **one** line, in row 7, under the header Severity,
Location / code, Message:

| Outcome | `C7` Severity | `D7` Location / code | `E7` Message |
| --- | --- | --- | --- |
| Success (run or validation) | `INFO` | `All input tables` | `Input validation passed. Scope, classifications, maturities and hedge eligibility remain caller responsibilities.` |
| Failure | `ERROR` | The error number (`Err.Number`) | The error's description, for example `Duplicate identifier: NS1` |

Only the **first** error is reported: correct it and validate again, and the
next error, if any, appears. The messages and their fixes are listed on
[Troubleshooting](Troubleshooting).

The INFO line is a reminder, not a finding: the workbook has checked the form
of the inputs and the attestations, while scope, classifications, maturities
and hedge eligibility remain the caller's
([Inputs](Inputs#-what-remains-the-callers-responsibility)).

---

## 🔢 Error numbers

| Number in `D7` | Constant | Raised by | Meaning |
| --- | --- | --- | --- |
| -2147219456 | `vbObjectError + 2048` | `CORE_BACVA` (`ERR_INPUT`) and `M_Main.CheckParameters` | Invalid input: any rule of [Inputs](Inputs) broken |
| -2147219455 | `vbObjectError + 2049` | `M_Main.CheckParameters` | The calculation date is outside 2025-01-01 to 2026-12-31 |
| Any other | — | VBA or Excel | An unexpected numerical or host error, propagated as it is |

Both numbers lie in the project range `vbObjectError + 2048` to `+ 4095`
reserved for K-CVA's own errors. An unexpected error is **not** converted into
a zero or into a successful-looking result: the run is reported as failed with
VBA's own number and description. `Err.Source` is `CORE_BACVA` or `M_Main`
for the project's own errors; it is not shown on Checks.

---

## 🧹 When the outputs are cleared

`M_Main.ClearOutputs` clears:

| Sheets | Range |
| --- | --- |
| CounterpartyCalc, NettingSetCalc, HedgeCalc, IndexCalc, Checks | `C7:K<last used row>`, contents only; formats stay |
| Results | `E7:E12`, then `C4` = `NOT RUN - inputs may have changed.` |

It runs:

- at the start of every Run CVA and Validate inputs;
- again when a run fails, before the error is written to Checks;
- on **Clear outputs**;
- on any edit of Params or an input sheet, through `Workbook_SheetChange`.

The clearing itself is not guarded: if it fails (for example because a sheet
was renamed), the error propagates as a host error and the operation is not
reported as a success.

---

## 🧷 Freshness

A result on Results always comes with `C4` = `CALCULATED - …` and a timestamp
in `E12`. Any later input edit removes it at once, so a figure on Results
belongs to the inputs on the sheets. Two cases are outside this rule:

- an edit made while macros are disabled: the event does not run, so the
  previous figures stay on Results although the inputs changed. Treat them as
  stale and press **Run CVA** once macros are enabled; it clears before it
  calculates;
- an edit to a sheet the event does not watch (README, Results, the
  calculation sheets, Checks, TestCatalogue): it does not clear anything,
  and it changes no input either.

---

## 🔗 Related

- [Inputs](Inputs) — what the outputs are calculated from
- [BA-CVA Overview](BA-CVA-Overview) — the formulas behind each column
- [Worked Example](Worked-Example) — the sample portfolio's figures
- [Troubleshooting](Troubleshooting) — Checks messages and fixes
- [How It Works](How-It-Works) · [Home](Home)
