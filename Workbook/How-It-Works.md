# ⚙️ How It Works

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Modules](https://img.shields.io/badge/Prototype_modules-4_%2B_ThisWorkbook-217346?style=flat-square)](#-module-map)
[![Core](https://img.shields.io/badge/Core-VBA_only,_no_Excel_objects-0969da?style=flat-square)](#-dependency-direction)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/K-CVA/blob/main/docs/REPOSITORY_STRUCTURE.md), [docs/VBA_HOUSE_STYLE.md](https://github.com/danielep71/K-CVA/blob/main/docs/VBA_HOUSE_STYLE.md) and the source under [`src/`](https://github.com/danielep71/K-CVA/tree/main/src) govern; where this page differs, the repository wins.

This page explains the VBA behind the prototype workbook: which module owns
what, the direction of the dependencies, the path of a run from a button to
the figures on Results, the order of the validations inside the core, how
identifiers are looked up, the numerical details, and the error policy. It is
meant for a reviewer reading the source next to it.

**Status on 2026-12-26:** no version, tag or workbook has been released;
v0.2.0 closed on 2026-12-26. The modules are the delivered prototype's, ported
with their executable statements unchanged, except the identifier lookups of
`CORE_BACVA` rewritten under #223 with identical results; the calculation is
**unvalidated**. Milestone v0.3.0 will change `M_Main` and the template, not
the core ([Workbook Guide](Workbook-Guide#-planned-layout-v030)).

---

## 🧩 Module map

The prototype workbook is built from the components that the `prototype`
configuration of
[`tools/vba-projects.json`](https://github.com/danielep71/K-CVA/blob/main/tools/vba-projects.json)
lists, imported in this order:

| Component | File | Lines | Role | Visibility |
| --- | --- | --- | --- | --- |
| `CORE_BACVA` | `src/core/CORE_BACVA.bas` | 328 | Pure calculation of Article 384 and the strict input validation | `Option Private Module` |
| `CVA_Functions` | `src/modules/CVA_Functions.bas` | 16 | Public facade: the three supported functions | Public |
| `M_Main` | `src/workbook/M_Main.bas` | 164 | Excel adapter: reads the tables, calls the facade, writes the outputs, the buttons | Public macros |
| `TEST_Prototype` | `tests/modules/TEST_Prototype.bas` | 87 | The 22 regression cases of TestCatalogue | `Option Private Module` |
| `ThisWorkbook` | `src/workbook/ThisWorkbook.cls` | 14 | Document module: invalidates results on input edits | — |

`ThisWorkbook.cls` is not imported as a class: the builder replaces the code
of the workbook's own ThisWorkbook module with its body.

Three more test modules live in `tests/modules/` and are **not** part of the
prototype workbook:

| Module | Purpose |
| --- | --- |
| `TEST_Harness` | The deterministic regression harness of the repository setup: one run per suite, stable case IDs, exact and tolerance assertions, expected errors, expected case and assertion counts, and a key=value log. It holds no CVA calculation |
| `TEST_Examples` | The neutral example suite of the harness, one case per kind of assertion, and the reference implementation of the cleanup pattern of the house style with its failure-path cases. Nothing in it is a CVA calculation |
| `TEST_BACVALookups` | The evidence of #223: runs the same inputs through the core before and after the lookup change and records results and errors exactly, plus a timed large case. Used by `tools/Compare-KCVA-BACVALookups.ps1` |

They are imported into a development workbook when needed
([INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#running-the-harness)).

---

## 🧭 Dependency direction

```text
 ThisWorkbook ──► M_Main ──► CVA_Functions ──► CORE_BACVA
 (event)          (adapter)  (facade)          (core)
                                ▲
 TEST_Prototype ────────────────┘
```

| Layer | May use | Must not |
| --- | --- | --- |
| Core (`CORE_BACVA`) | VBA only | Touch any Excel object, worksheet, range, UI, file, network or mutable module state; name the facade, adapter or tests |
| Facade (`CVA_Functions`) | The core | Hold formulas of its own; mutate Excel state; turn an error into a zero |
| Adapter (`M_Main`, `ThisWorkbook`) | The facade, the workbook's own sheets | Hold regulatory formulas |
| Tests (`TEST_Prototype`) | The facade | Enter the production import set of a future release |

The repository's `vba-dependencies` gate checks these boundaries by name, and
`vba-public-api` checks that the public declarations of `src/modules/` match
[docs/PUBLIC_API.txt](https://github.com/danielep71/K-CVA/blob/main/docs/PUBLIC_API.txt)
one to one ([Development and Governance](Development-and-Governance)).
The core holds only local variables and constants: two runs with the same
inputs give the same results.

---

## ▶️ The path of a run

The **Run CVA** button calls `M_Main.RunCVA`, which calls the private
`Execute(ValidateOnly:=False)` and then activates Results. **Validate inputs**
calls `Execute(True)` and activates Checks. The builder uses
`M_Main.RunCVA_Silent`, which returns `Execute`'s outcome as text (`OK`, or
`FAILED: <message>`) without activating a sheet.

`Execute` runs, under one error handler:

| # | Step | What happens |
| --- | --- | --- |
| 1 | `ClearOutputs` | Clears the calculation sheets, Checks and `Results!E7:E12`; `C4` = `NOT RUN - inputs may have changed.` |
| 2 | `CheckParameters` | `Params!E7` is a number within 2025-01-01 to 2026-12-31 (else `+2049`); `E8` is three uppercase letters; `E9` is `Y` |
| 3 | `ReadTable` × 5 | Reads `ListObjects(1).DataBodyRange.Value2` of Counterparties, NettingSets, SingleNameHedges, IndexHedges and IndexConstituents, drops wholly blank rows, returns a one-based 2-D array, or `Empty` for a table with no data row |
| 4 | `CVA_Functions.CVA_Calculate` | Delegates to `CORE_BACVA.Calculate`, which validates everything and calculates, or raises |
| 5a | Validate only | `C4` = `VALIDATED - press Run CVA to write results.` |
| 5b | Run | `WriteDetail` writes elements 0 to 3 to the four calculation sheets from `C7`; Results `E7` = element 4, `E8` = 5, `E9` = 7, `E10` = 6, `E11` = `Params!E8`, `E12` = `Now`; `C4` = `CALCULATED - prototype. Review Checks and calculation detail.` |
| 6 | Checks | `C7:E7` = `INFO`, `All input tables`, the reminder of the caller's responsibilities |

On any error the handler saves `Err.Number` and `Err.Description`, calls
`ClearOutputs` again, writes `FAILED - no capital result. See Checks.` in
`C4`, writes `ERROR`, the number and the description on Checks row 7, and
returns `FAILED: <message>`. If that cleanup itself fails, the error is not
caught again: it reaches the caller as a host error, so a failed operation is
never labelled a success.

`ReadTable` uses `Value2`, so dates arrive as numbers and currency-formatted
cells as plain `Double` values. A row counts as used when any of its cells is
a cell error or non-empty text after conversion; a formula returning `""` in
every cell makes a row blank.

No macro changes `Application.Calculation`, `EnableEvents`, `ScreenUpdating`,
`DisplayAlerts` or the status bar. Writing outputs does not re-enter the
change event, because the outputs live on sheets the event does not watch.

---

## 🔍 Inside `CORE_BACVA.Calculate`

`Calculate(CP, NS, SN, IX, IC)` takes five one-based, rectangular 2-D Variant
arrays (or `Empty` for an absent optional table) and works in one pass per
table, validating each value just before it uses it:

1. **Counts.** `CountRows` of each table; `Empty` counts 0, a non-array raises
   `Expected a table array.` No counterparty or no netting set raises
   `At least one counterparty and netting set are required.`
2. **Identifiers.** `IndexIDs` on the ID column of Counterparties, NettingSets,
   SingleNameHedges and IndexHedges: duplicate and blank checks, and the
   sorted index used by the lookups ([below](#-identifier-lookups)).
3. **Counterparties.** ID, name, and the Table 1 risk weight from
   `RiskWeight(sector, quality)`; the four accumulators (SCVA, SNH, HMA,
   residual) start at 0.
4. **Netting sets.** Find the counterparty (`FindID`), count it as seen, read
   EAD (zero allowed) and maturity (positive), set DF from IMM (`Y` → 1,
   `N` → `Discount(M)`), require in scope `Y`, then add
   RW × M × EAD × DF / α to the counterparty's SCVA and write the netting-set
   detail row.
5. **Coverage.** A counterparty seen by no netting set raises
   `Counterparty without a netting set.`
6. **Single-name hedges.** Find the counterparty, the reference risk weight,
   maturity and notional (positive), the correlation from the relationship
   (`DIRECT` 1, `RELATED` 0.8, `SECTOR` 0.5), require eligible `Y`, compute
   H = RW × M × N × DF with `Discount(M)`, add r·H to SNH and (1 − r²)·H² to
   HMA, write the detail row.
7. **Constituent duplicates.** Sort the (index, constituent) pairs and mark
   every row equal to an earlier one.
8. **Constituents.** Every row, orphans included, before any aggregation:
   index key, risk weight, weight in (0, 1], constituent ID, duplicate mark.
9. **Index hedges.** Maturity and notional (positive), require eligible `Y`,
   then scan the constituents of that index: the weights must sum to 1 within
   1E-10; RW = 0.7 × Σ weight × RW; IH += RW × M × N × `Discount(M)`.
10. **Aggregation.** For each counterparty, residual = SCVA − SNH; sums of
    SCVA, SCVA², residual, residual² and HMA.
11. **Capital.**
    `U  = DS × √[(ρ × ΣSCVA)² + (1 − ρ²) × ΣSCVA²]`;
    `H  = √[(ρ × Σresidual − IH)² + (1 − ρ²) × Σresidual² + ΣHMA]`;
    total = U when there is no hedge row (NH + NI = 0), otherwise
    β × U + DS × (1 − β) × H.

It returns `Array(COut, NOut, HOut, IOut, KU, KH, Total, IH)`. Nothing is
rounded, a negative residual stays negative, and no partial result is ever
returned: the first invalid value raises and the arrays are discarded.

<a id="constants"></a>

## 🔢 Constants

The regulatory constants are private constants of `CORE_BACVA`, not cells:

| Constant | Value | Use |
| --- | --- | --- |
| `ALPHA` | 1.4 | Divides each netting set's contribution to SCVA |
| `RHO` | 0.5 | Correlation between counterparties in U and H |
| `DS` | 0.65 | Discount scalar on U and on the hedged component |
| `BETA` | 0.25 | Weight of U in the full BA-CVA |
| `ERR_INPUT` | `vbObjectError + 2048` | The error raised for any invalid input |

The index factor 0.7, the correlations 1, 0.8 and 0.5, the rate 0.05 in the
discount factor and the Table 1 risk weights are literals in the procedures
that use them. The values shown on Params are for reference only and are not
read.

---

## 🔢 Numerical details

**Discount factor.** `Discount(M)` computes x = 0.05 × M and returns
(1 − e^(−x)) / x. When x < 1E-05 (a maturity under 0.0002 years) it uses the
series 1 − x/2 + x²/6 − x³/24 instead, to avoid cancellation in 1 − e^(−x)
near zero. A maturity of zero or less raises `Maturity must be positive.`

| M (years) | DF (as a `Double`, printed to 16 significant digits) |
| --- | --- |
| 1 | 0.9754115099857197 |
| 2 | 0.9516258196404048 |
| 3 | 0.9286134904996145 |
| 4 | 0.9063462346100909 |
| 5 | 0.8847968677143805 |

**Arithmetic.** All amounts are `Double`; the square roots use `Sqr`, the
powers `^`. Results are written unrounded.

**Typed numbers.** `Number(value, label, allowZero)` accepts only the numeric
Variant types (`Byte`, `Integer`, `Long`, `Single`, `Double`, `Currency`,
`Decimal`); text, Boolean, `Empty`, `Null` and cell errors are refused, as are
negative values, and zero unless allowed.

**Text.** `Text(value)` accepts only a `String`, trims it and refuses a blank
result; codes are then compared exactly (`"Y"`, `"FIN"`, …).

---

## 🔎 Identifier lookups

Since #223, identifiers are not looked up by scanning rows.

- **`IndexIDs(Data, Keys, Order)`** reads column 1 of a table. It finds the
  first row that is blank or not text, keeps the trimmed keys of the rows
  before it, and sorts their row numbers with `SortRows`. Among those rows it
  raises `Duplicate identifier: <ID>` at the earliest row equal to an earlier
  one; otherwise, if an invalid row exists, it raises the error `Text` gives
  for that row. The result is exactly what the prototype's row-by-row scan
  raised.
- **`SortRows`** is a stable bottom-up **merge sort** of row numbers, ordered
  by `StrComp(…, vbTextCompare)`, optionally on a second key (used for the
  (index, constituent) pairs).
- **`FindID`** is a **binary search** of the sorted rows with the same
  comparison. Duplicates have been refused, so at most one row matches; no
  match raises `Unknown identifier: <ID>`.
- Tables are passed `ByRef` to these helpers, so they are read without being
  copied.

**Why `StrComp` and not a dictionary.** A first version of #223 used a
text-mode `Scripting.Dictionary` per table. An Excel run on 2026-12-19 (Excel
16.0.20527.20194, locale it-IT) found that the dictionary tells apart
identifiers that `StrComp` in text mode treats as equal: full-width letters, a
soft hyphen, the ligature fi, hiragana against katakana. Sorting and searching
with `StrComp` itself keeps the prototype's equality by construction. The
`TEST_BACVALookups` evidence showed bit-identical results and identical errors
before and after the change
([tests/README.md](https://github.com/danielep71/K-CVA/blob/main/tests/README.md#identifier-lookups)).
`StrComp` in text mode follows the Windows locale.

Each index still scans the constituent table to sum its weights, so the cost
grows with indices × constituents; the prototype is intended for small review
portfolios.

---

## 🧯 Error policy

| Rule | How the prototype applies it |
| --- | --- |
| Invalid input raises a documented error | `CORE_BACVA.Reject` raises `ERR_INPUT` (`vbObjectError + 2048`) with source `CORE_BACVA`; `M_Main.CheckParameters` raises `+2048` or `+2049` with source `M_Main` |
| No partial result | `Calculate` builds its arrays locally and returns only at the end |
| No successful-looking zero | The facade passes every error through; the adapter reports it as `FAILED` and leaves the outputs blank |
| Unexpected errors propagate | VBA or Excel errors keep their own number and description and are reported the same way |
| Cleanup errors are not hidden | A failure of `ClearOutputs` inside the error handler propagates instead of being reported as success |
| No global state | No `Application` setting is changed; the core keeps no module-level state |

The house style allocates K-CVA's own errors in `vbObjectError + 2048` to
`+ 4095`; the prototype uses the first two numbers.

---

## 🔗 Related

- [Outputs and Checks](Outputs-and-Checks) — what each array element becomes on the sheets
- [Worksheet Functions](Worksheet-Functions) — the facade's three functions
- [Inputs](Inputs) — the rules behind each check
- [BA-CVA Overview](BA-CVA-Overview) — the formulas of Article 384
- [Development and Governance](Development-and-Governance) · [Home](Home)
