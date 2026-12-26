# 🗺️ Workbook Guide

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Sheets](https://img.shields.io/badge/Sheets-14-217346?style=flat-square)](#-the-14-sheets)
[![Layout](https://img.shields.io/badge/Layout-v0.3.0_alignment_planned-0969da?style=flat-square)](#-planned-layout-v030)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/contracts/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) and the template [`src/workbook/CVA_Template.xlsx`](https://github.com/danielep71/K-CVA/blob/main/src/workbook/CVA_Template.xlsx) govern; where this page differs, the repository wins.

This page walks through the prototype workbook sheet by sheet: what each
sheet is for, which cells you may edit, the Excel tables the engine reads, the
four buttons on README, how an input edit invalidates the results, and the
status line on Results. The sheets come from the macro-free template
`src/workbook/CVA_Template.xlsx`; a built workbook adds only the VBA and the
buttons ([Getting Started](Getting-Started)).

**Status on 2026-12-26:** no version, tag or workbook has been released.
Milestone v0.2.0 closed on 2026-12-26 with the template ported byte for byte
from the delivered prototype; the prototype is **unvalidated**. Milestone
v0.3.0, *Workbook alignment*, will restructure the sheets, styles and formats
described here ([planned layout](#-planned-layout-v030)).

---

## 🧭 The 14 sheets

In tab order. "Editable" means the cells a user types into; every other cell
is written by the macros or is fixed text. No sheet is protected in the
prototype, so nothing stops an edit outside the editable cells: keep to them.

| # | Sheet | Role | Tab colour | Editable | Written by |
| --- | --- | --- | --- | --- | --- |
| 1 | README | Guidance and buttons | `265A99` | None | `M_Main.InstallButtons` (the buttons) |
| 2 | Params | Inputs and reference parameters | none | `E7:E9` | The user |
| 3 | Counterparties | Input table `tblCounterparties` | none | Table body | The user |
| 4 | NettingSets | Input table `tblNettingSets` | none | Table body | The user |
| 5 | SingleNameHedges | Input table `tblSingleNameHedges` | none | Table body | The user |
| 6 | IndexHedges | Input table `tblIndexHedges` | none | Table body | The user |
| 7 | IndexConstituents | Input table `tblIndexConstituents` | none | Table body | The user |
| 8 | Results | Portfolio results | `265A99` | None | Run CVA, Validate inputs, Clear outputs |
| 9 | CounterpartyCalc | Calculation detail per counterparty | none | None | Run CVA |
| 10 | NettingSetCalc | Calculation detail per netting set | none | None | Run CVA |
| 11 | HedgeCalc | Calculation detail per single-name hedge | none | None | Run CVA |
| 12 | IndexCalc | Calculation detail per index hedge | none | None | Run CVA |
| 13 | Checks | Validation and run messages | none | None | Run CVA, Validate inputs, Clear outputs |
| 14 | TestCatalogue | Regression cases | none | None | Run tests |

Every sheet shares one frame: a black band in row 1 with `K-CVA` in Aptos 14
amber (`FFC000`), a blue band (`265A99`) in row 2 with the sheet title in
Aptos 18 bold white, and a one-paragraph description in row 3 in Aptos 9 grey
(`595959`). Columns A and B are narrow margins (widths 4.7 and 3.3); the two
title bands start in column B and are merged across the sheet, and all other
content starts in column C. Gridlines are off and the zoom is 85 %. On every sheet but
README and Results the header row is row 6, named `<Sheet>_Header` (for
example `Counterparties_Header` = `Counterparties!$C$6`), in Aptos 9 bold white
on `1F3864`, and panes are frozen at `E7`. Editable cells are pale yellow
(`FFF2CC`); output cells are pale blue-grey (`F2F5FA`, `E9EFF7` on Results);
the fixed reference values on Params are grey (`E7E6E6`).

---

## 📘 README

The landing sheet. Rows 7 to 16 hold the delivered package's guidance in a
**Start, 1. Parameters, 2. Counterparties, 3. Exposures, 4. Hedges,
5. Calculate, 6. Test, 7. Extend, Limits, Status** list:

| Row | Topic | What it says, in short |
| --- | --- | --- |
| 7 | Start | How the delivered package was built; replaced by [Getting Started](Getting-Started) |
| 8 | 1. Parameters | Set the calculation date and reporting currency on Params; all amounts already in that currency |
| 9 | 2. Counterparties | Unique counterparties with Table 1 sector and credit-quality codes; each needs one or more netting sets |
| 10 | 3. Exposures | Supplied EAD and effective maturity on NettingSets; `IMM=Y` sets the discount factor to 1; confirm Article 382 scope |
| 11 | 4. Hedges | Eligible single-name hedges, or one pre-aggregated row per index with every constituent and its decimal weight; an empty hedge table selects the unhedged formula |
| 12 | 5. Calculate | Run CVA writes Results and the four calculation sheets; Validate inputs clears outputs and checks the complete input set |
| 13 | 6. Test | Run tests executes 22 cases against the VBA engine; expected values are independently derived, not published benchmarks |
| 14 | 7. Extend | Add rows within the Excel tables or with Tab from the last table cell; wholly blank rows are tolerated; do not paste records outside a table |
| 15 | Limits | No SA-CVA, eligibility determination, EAD simulation, maturity derivation or FX conversion; positive hedge notionals only; no bank reconciliation or CSV import |
| 16 | Status | Source and structure checked when the package was prepared; native Excel runs were still to be done; no embedded macros until built |

Row 7 and row 16 describe the package as it was delivered on 2026-11-08: the
build instructions name a ZIP and a `K-CVA_Prototype.xlsm`, and the status
predates the Excel runs of #181, #182 and the v0.2.0 closeout. The template is
kept byte for byte; the repository's instructions replace that text
([porting record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md#running-and-acceptance-limits)).

### The four buttons

`M_Main.InstallButtons` deletes any shape on README whose name starts with
`CVA_Button_`, then draws four rounded rectangles in a row (150 × 28 points,
dark blue `RGB(31, 56, 100)` with white text), named `CVA_Button_0` to
`CVA_Button_3`. Each `OnAction` is qualified by the workbook's own name, so a
button never runs a macro of another open workbook.

| Shape | Caption | Macro |
| --- | --- | --- |
| `CVA_Button_0` | Run CVA | `RunCVA` |
| `CVA_Button_1` | Validate inputs | `ValidateInputs` |
| `CVA_Button_2` | Clear outputs | `ClearOutputs` |
| `CVA_Button_3` | Run tests | `RunPrototypeTests` |

The builder runs `InstallButtons` and its `buttons` step checks the four
shapes against `tools/vba-projects.json`. In a workbook built by hand, run it
once yourself.

---

## ⚙️ Params

Calculation parameters in a **Code, Description, Value, Reference** layout,
header row 6:

| Row | Code | Value in the template | Editable | Read by the engine |
| --- | --- | --- | --- | --- |
| 7 | `AsOfDate` | 2026-11-08 (`yyyy-mm-dd`) | Yes | Yes: must be an Excel date from 2025-01-01 to 2026-12-31 |
| 8 | `ReportingCcy` | `EUR` | Yes | Yes: three uppercase letters; copied to Results `E11` |
| 9 | `CurrencyConfirmed` | `Y` | Yes | Yes: must be `Y` |
| 10 | `Alpha` | 1.4 | No | No: shown for reference |
| 11 | `Rho` | 0.5 | No | No |
| 12 | `DS` | 0.65 | No | No |
| 13 | `Beta` | 0.25 | No | No |
| 14 | `IndexFactor` | 0.7 | No | No |

Rows 10 to 14 are **displayed values only**: the engine uses its own
constants in `CORE_BACVA`, so changing a grey cell changes nothing but the
display. Row 17 gives the regulatory source (the consolidated CRR of
26 June 2026), and rows 19 to 27 show Table 1 of Article 384, the sector codes
with their descriptions and risk weights for CQS 1–3 and for CQS 4–6 or
unrated ([Inputs](Inputs#-params)).

---

## 📥 The five input sheets

Each holds one Excel table (ListObject) in `C6`, style `TableStyleMedium2`,
prepared with twelve body rows (rows 7 to 18). The engine reads the **whole
data body** of the first table on the sheet; rows wholly blank are skipped and
anything outside the table is ignored.

| Sheet | Table | Range in the template | Columns |
| --- | --- | --- | --- |
| Counterparties | `tblCounterparties` | `C6:F18` | CounterpartyID, Name, Sector, Credit quality |
| NettingSets | `tblNettingSets` | `C6:H18` | NettingSetID, CounterpartyID, EAD (rep ccy), Maturity (years), IMM (Y/N), In scope (Y/N) |
| SingleNameHedges | `tblSingleNameHedges` | `C6:J18` | HedgeID, CounterpartyID, Reference sector, Reference quality, Maturity (years), Notional (rep ccy), Relationship, Eligible (Y/N) |
| IndexHedges | `tblIndexHedges` | `C6:F18` | IndexID, Weighted maturity (years), Full notional (rep ccy), Eligible (Y/N) |
| IndexConstituents | `tblIndexConstituents` | `C6:G18` | IndexID, ConstituentID, Sector, Credit quality, Weight |

Coded columns carry in-cell drop-down lists (sector, credit quality,
relationship, Y/N) over rows 7 to 10006. To add a record, type in the first
empty table row or press Tab in the last cell of the table so that Excel
extends it. Do not paste records below a table: they are not input records.
The column rules are on [Inputs](Inputs).

---

## 📤 Results and the calculation sheets

**Results** (tab `265A99`) holds the portfolio figures in `E7:E12`
(unhedged BA-CVA, hedged component before DS, index hedge offset IH, BA-CVA
own funds requirement, reporting currency, calculation time) and the status
line in `C4`. **CounterpartyCalc**, **NettingSetCalc**, **HedgeCalc** and
**IndexCalc** receive one row per record from `C7` down, under the header in
row 6, each with the intermediate values of Article 384. **Checks** has one
line, row 7: Severity, Location / code, Message. The columns and formulas are
on [Outputs and Checks](Outputs-and-Checks).

### The status line `Results!C4`

| Text | When |
| --- | --- |
| `NOT RUN - build the .xlsm and press Run CVA.` | In the template, before any run |
| `NOT RUN - inputs may have changed.` | After Clear outputs, after an input edit, and at the start of every run |
| `VALIDATED - press Run CVA to write results.` | After Validate inputs found no error |
| `CALCULATED - prototype. Review Checks and calculation detail.` | After a successful Run CVA |
| `FAILED - no capital result. See Checks.` | After a run or validation that failed |

---

## 🧪 TestCatalogue

Rows 7 to 28 hold cases `T01` to `T22`: description, expected value (or
`INVALID INPUT`), the actual VBA value and the result. Until **Run tests**
runs, every result reads `NOT RUN` and `G4` shows `0 / 22 PASS` from the
formula `=COUNTIF(G7:G28,"PASS")&" / 22 PASS"`. The tests build their inputs
in code and leave the portfolio on the input sheets unchanged
([Test Catalogue](Test-Catalogue)).

---

## 🔄 Input edits invalidate the results

`ThisWorkbook` handles `Workbook_SheetChange`: an edit on **Params,
Counterparties, NettingSets, SingleNameHedges, IndexHedges or
IndexConstituents** calls `M_Main.ClearOutputs`, which clears

- `C7:K<last used row>` on CounterpartyCalc, NettingSetCalc, HedgeCalc,
  IndexCalc and Checks;
- `Results!E7:E12`;

and writes `NOT RUN - inputs may have changed.` in `Results!C4`. A figure on
Results therefore always belongs to the inputs as they are, or there is no
figure. The handler needs macros enabled; with macros disabled no result can
be produced in the first place. No Excel application setting (calculation
mode, events, screen updating) is changed by any macro of the workbook.

Every run also starts by clearing, and a failed run clears again before it
writes the error, so a failed run never leaves a stale result behind.

---

## 🧱 Planned layout (v0.3.0)

Milestone **v0.3.0 — Workbook alignment** (due 2027-02-26) brings the
workbook to K-CVA's house layout. No formula or result changes: the 22 cases
and the sample portfolio must give the same values.

| Issue | Scope |
| --- | --- |
| [#245](https://github.com/danielep71/K-CVA/issues/245) | Coordinate v0.3.0 alignment of the workbook template with the house layout |
| [#246](https://github.com/danielep71/K-CVA/issues/246) | Define the workbook layout contract and its template gate |
| [#247](https://github.com/danielep71/K-CVA/issues/247) | Restructure the template's sheets: Cover, Home, role order and tab colours |
| [#248](https://github.com/danielep71/K-CVA/issues/248) | Apply the common sheet frame and styles to every sheet |
| [#249](https://github.com/danielep71/K-CVA/issues/249) | Align input, parameter and output formats with the reference workbooks |
| [#250](https://github.com/danielep71/K-CVA/issues/250) | Protect the workbook and add the navigation bar |
| [#251](https://github.com/danielep71/K-CVA/issues/251) | Add a K-CVA Ribbon tab for the workbook commands |
| [#252](https://github.com/danielep71/K-CVA/issues/252) | Add CSV import staging sheets for the input tables |
| [#272](https://github.com/danielep71/K-CVA/issues/272) | Add the Dashboard and Reports output sheets |
| [#273](https://github.com/danielep71/K-CVA/issues/273) | Record runs in RunHistory and ResultsHistory |
| [#274](https://github.com/danielep71/K-CVA/issues/274) | Reconcile results with a bank's own figures |
| [#275](https://github.com/danielep71/K-CVA/issues/275) | Add COREP report sheets for CVA risk |
| [#276](https://github.com/danielep71/K-CVA/issues/276) | Add the FormulaTest sheet for the worksheet functions |

In short, the target workbook:

- opens on a **Cover** front page (version, reporting date, last run and key
  figures, a notice while macros are disabled) and a **Home** sheet (what
  K-CVA does, the steps of a run, a link to every sheet), with **README**
  moved to the end as the reference sheet;
- orders the sheets by role (start, inputs, staging, outputs, reconciliation,
  COREP, reference and tests) with one tab colour per role;
- reserves column A for a navigation bar and column B as a margin, puts the
  title block in column C and the header row in row 4, uses Aptos throughout
  at zoom 100 with no merged cells in tables;
- replaces the Excel tables with fixed pre-formatted input ranges, reads every
  parameter through a workbook name equal to its code, and gives Checks the
  columns Severity, Sheet, Row, Reference, Message, Origin, Code and Field;
- protects every sheet and the structure without a password, leaving only
  input cells unlocked, and moves the commands from README buttons to a
  **K-CVA** Ribbon tab;
- adds CSV import staging, Dashboard and Reports, run history, reconciliation
  with a bank's own figures, COREP sheets for CVA risk and a FormulaTest sheet.

Until those issues land, this page describes the workbook as it is.

---

## 🔗 Related

- [Getting Started](Getting-Started) — building the workbook
- [Inputs](Inputs) — every input column and rule
- [Outputs and Checks](Outputs-and-Checks) — every output column
- [How It Works](How-It-Works) — the macros behind the buttons
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
