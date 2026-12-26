# 🛠️ Troubleshooting

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Errors](https://img.shields.io/badge/Input_error-vbObjectError_%2B_2048-b60205?style=flat-square)](Troubleshooting)
[![Date window](https://img.shields.io/badge/Date_window-2025--01--01_to_2026--12--31-d93f0b?style=flat-square)](Troubleshooting)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** The source [`src/core/CORE_BACVA.bas`](https://github.com/danielep71/K-CVA/blob/main/src/core/CORE_BACVA.bas), [`src/workbook/M_Main.bas`](https://github.com/danielep71/K-CVA/blob/main/src/workbook/M_Main.bas), the [input contract](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) and [INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#building-and-synchronising-the-workbook) govern; where this page differs, the repository wins.

Every message the prototype workbook and its scripts can show, what causes
it and what to do. Messages are quoted exactly as the source writes them.
The workbook stops at the **first** error it meets, clears every result and
reports that one error on **Checks**; fix it and run again, and the next
error, if any, appears.

**Status on 2026-12-26:** no version, tag or workbook has been released; a
workbook is built from source. Milestone v0.2.0 *Prototype setup* closed on
2026-12-26. The prototype is **unvalidated**: a run that succeeds shows only
that the inputs passed its checks, not that the figure is right. The open
milestone is v0.3.0 *Workbook alignment*, which will change the Checks
layout ([#249](https://github.com/danielep71/K-CVA/issues/249)).

---

## 🚦 Statuses

`Results!C4` says what state the workbook is in; **Checks** row 7 says why.

| `Results!C4` | Checks row 7 | Meaning | What to do |
| --- | --- | --- | --- |
| `NOT RUN - build the .xlsm and press Run CVA.` | Empty | The template as delivered, or a workbook that has never run | Build the workbook ([Building and Synchronising](Building-and-Synchronising)), enable macros, press **Run CVA** |
| `NOT RUN - inputs may have changed.` | Empty | **Clear outputs** was pressed, or a cell on Params, Counterparties, NettingSets, SingleNameHedges, IndexHedges or IndexConstituents was edited, which clears every result | Press **Run CVA** again |
| `VALIDATED - press Run CVA to write results.` | `INFO`, *All input tables*, *Input validation passed…* | **Validate inputs** ran the full calculation and found no error, but writes no result | Press **Run CVA** |
| `CALCULATED - prototype. Review Checks and calculation detail.` | `INFO`, *All input tables*, *Input validation passed. Scope, classifications, maturities and hedge eligibility remain caller responsibilities.* | The run succeeded; Results and the four calculation sheets hold its figures | Review them; remember the prototype is unvalidated |
| `FAILED - no capital result. See Checks.` | `ERROR`, the error number, the message | The run stopped; every result was cleared | Find the message below |

On **TestCatalogue**, `NOT RUN` in column G means the **Run tests** macro has
not run in this workbook; `FAIL` with `ERROR <number>` in column F means the
engine raised an unexpected error for that case
([Test Catalogue](Test-Catalogue#how-a-case-passes)).

### Error numbers on Checks

Checks `D7` shows the VBA error number:

| Number | As written in the source | Kind |
| --- | --- | --- |
| −2147219456 | `vbObjectError + 2048` | Invalid input or parameter |
| −2147219455 | `vbObjectError + 2049` | Calculation date outside the prototype's window |
| Any other | — | An unexpected Excel or VBA error, reported as it was raised; the run is `FAILED`, never a zero result |

---

## 📅 Parameter errors (Params)

`M_Main` checks Params before reading any table.

| Message | Cause | Fix |
| --- | --- | --- |
| `Calculation date required.` | `Params!E7` is empty or holds an error value | Enter the calculation date |
| `Calculation date must be an Excel date.` | `E7` holds text, for example `2026-11-08` typed as text | Enter a real Excel date (the cell value must be numeric) |
| `Prototype supports dates from 2025-01-01 through 2026-12-31.` | `E7` is before 1 January 2025 or after 31 December 2026 (error `vbObjectError + 2049`) | Use a date in the window. **From 1 January 2027 a current date is rejected**: the window is fixed in the code, and widening it is a code change, not a setting |
| `Currency error.` | `Params!E8` holds an error value | Enter the currency code |
| `Enter a three-letter uppercase reporting currency.` | `E8` is not exactly three characters `A`–`Z`, for example `eur` or `EURO` | Enter a code such as `EUR` |
| `Confirm all amounts are already in reporting currency.` | `Params!E9` is not exactly `Y` | Convert every amount to the reporting currency yourself, then enter `Y`. The prototype does no FX conversion |

The regulatory constants shown on Params (alpha 1.4, rho 0.5, DS 0.65,
beta 0.25, index factor 0.7, the Table 1 risk weights) are **reference
information**: the engine uses the values fixed in `CORE_BACVA`, so editing
those cells changes nothing except clearing the results.

---

## 🧾 Input errors (the five tables)

Raised by `CORE_BACVA.Calculate`, all with `vbObjectError + 2048`. The core
checks in this order, so the first error in this order is the one reported:
identifiers of Counterparties, NettingSets, SingleNameHedges and IndexHedges;
each counterparty; each netting set; counterparties without a netting set;
each single-name hedge; each index constituent; each index.

### Tables and rows

| Message | Cause | Fix |
| --- | --- | --- |
| `At least one counterparty and netting set are required.` | Counterparties or NettingSets has no used row | Enter at least one of each |
| `Counterparty without a netting set.` | A counterparty is named by no netting set | Add its netting set, or delete the counterparty row |
| `Expected a table array.` | A table argument that is neither a 2-D array nor `Empty`; only reachable by calling `CVA_Calculate` from your own code | Pass a one-based 2-D array, or `Empty` for an empty optional table |

A row whose every cell is blank is ignored. A row with **any** value,
including an error value, is read and checked in full: a partly filled row
never disappears silently, it fails.

### Identifiers and text

| Message | Cause | Fix |
| --- | --- | --- |
| `Required text is missing.` | A required text cell is empty or holds an error value (`#N/A` …) | Fill it |
| `Expected text code or identifier.` | A text cell holds a number, date or Boolean, for example an ID `123` stored as a number | Enter it as text (format the cell as Text, or prefix with `'`) |
| `Blank text or identifier.` | A text cell holds only spaces | Enter a value |
| `Duplicate identifier: <ID>` | Two rows of the same table share an ID. IDs are trimmed and compared **case-insensitively** with `StrComp` in text mode, so `ns1` and `NS1` are the same, and so are characters the Windows locale equates (full-width letters, a soft hyphen, ligatures, kana) | Make the IDs unique. The message names the later row's ID |
| `Unknown identifier: <ID>` | A netting set or single-name hedge names a counterparty, or a constituent names an index, that does not exist | Correct the key or add the missing row |
| `Duplicate index constituent.` | The same constituent ID appears twice in one index | Merge the rows; constituent IDs are unique within each index |

### Codes

Codes are uppercase and exact; the drop-down lists on the input sheets
offer the valid ones.

| Message | Cause | Fix |
| --- | --- | --- |
| `Invalid sector code.` | Sector not one of `SOV`, `PSE`, `FIN`, `IND`, `CONS`, `TECH`, `HEALTH`, `OTHER` | Use a code from Params (sector definitions) |
| `Invalid credit quality.` | Quality not one of `CQS1_3`, `CQS4_6`, `UNRATED` | Use one of the three |
| `IMM must be Y or N.` | NettingSets *IMM* not `Y` or `N` | Enter `Y` for a netting set under the internal model method (discount factor 1), otherwise `N` |
| `Invalid Article 386(3)(a) relationship.` | Single-name *Relationship* not `DIRECT`, `RELATED` or `SECTOR` | Use the relationship of Article 386(3)(a)(i), (ii) or (iii) |

### Numbers

The label names the column: `EAD`, `Netting-set maturity`,
`Single-name maturity`, `Single-name notional`, `Constituent weight`,
`Index maturity`, `Index notional`.

| Message | Cause | Fix |
| --- | --- | --- |
| `<label>: number required.` | The cell is empty or holds an error value | Enter the number |
| `<label>: typed numeric value required.` | The cell holds text that looks like a number (`"10000000"`), or a Boolean | Re-enter it as a number; numbers stored as text are rejected, never converted |
| `<label>: negative value.` | Below zero | Enter a value of zero or more |
| `<label>: positive value required.` | Zero where it is not allowed: everything except EAD must be positive | Enter a positive value; only EAD may be 0 |
| `Constituent weight exceeds 1.` | A weight above 1 | Weights are decimals: 0.6, not 60 |
| `Index constituent weights must sum to 1.` | An index's weights differ from 1 by more than 1E-10 | Correct the weights; they are never normalised for you |
| `Maturity must be positive.` | `CVA_Discount` called with a maturity of zero or less (in a run, the column check above fires first) | Pass a positive maturity |

### Caller confirmations

The prototype makes no scope or eligibility decision: it asks the caller to
confirm them.

| Message | Cause | Fix |
| --- | --- | --- |
| `Confirm Article 382 scope for every netting set.` | A netting set's *In scope* is not `Y` | Remove netting sets that are out of scope; only in-scope ones may be entered |
| `Hedge eligibility must be confirmed.` | A single-name hedge's *Eligible* is not `Y` | Remove ineligible hedges; only Article 386 eligible hedges may be entered |
| `Index eligibility must be confirmed.` | An index hedge's *Eligible* is not `Y` | As above |

See [Inputs](Inputs) for each column's rule.

---

## 📉 Results that look wrong

| Symptom | Explanation |
| --- | --- |
| Results vanished after an edit | `Workbook_SheetChange` clears all results when any cell of an input sheet changes, so no stale figure can sit next to new inputs. Run again |
| Capital went **up** after adding a hedge | An overhedge: the residual `SCVA − SNH` turns negative and is kept, not floored, inside the hedged formula (TestCatalogue T10). Check the hedge notionals |
| With no hedges, the result equals `Results!E7` rather than the weighted formula | With no single-name and no index hedge rows at all, the result is the unhedged component alone (Article 384(3)); with one or more, the full formula of Article 384(2) applies |
| HMA looks enormous | HMA is in currency **squared** |
| The hedged component exceeds the result | It is shown **before** the DS factor; the result is `0.25 × U + 0.65 × 0.75 × H` |
| A number differs in the last digits from a reference | The calculation sheets display two decimals (`#,##0.00`) and discount factors six; the cells hold the full value, and the engine rounds no intermediate. Compare unrounded values |
| Two index rows for the same index | Enter one pre-aggregated row per index, with full notional and notional-weighted maturity |

---

## 🖱️ Macros, buttons and Excel

| Problem | Cause and fix |
| --- | --- |
| The buttons do nothing, or Excel says macros are disabled | Macros are disabled for the file. Enable them only after reviewing the package and as your organisation's policy allows; the scripts never change macro security |
| No buttons, and Alt+F8 lists no macro | You opened `src/workbook/CVA_Template.xlsx`, the macro-free template. Build the `.xlsm` |
| Buttons missing in a hand-built workbook | Run `M_Main.InstallButtons` once |
| A compile error after a manual import | A module is missing or `ThisWorkbook.cls` was imported as a class. Start again from the template, import every `.bas` under `src` plus `tests/modules/TEST_Prototype.bas`, and paste the `ThisWorkbook` code into the existing document module |
| Tools → References shows `MISSING:` | The project needs only the four default references (Visual Basic For Applications, Microsoft Excel 16.0 Object Library, OLE Automation, Microsoft Office 16.0 Object Library); no other is approved. Untick the missing one if it is not among them, otherwise repair the Office installation |
| Excel for Mac, the web, iPhone or 32-bit | Not supported. Windows desktop Excel, 64-bit, is the target |

---

## 🧰 Build, export and synchronisation messages

All scripts print `REFUSED: <reason>` and exit with **2** when they refuse,
having changed nothing.

### Refusals

| Message | Script | Fix |
| --- | --- | --- |
| `git was not found on PATH.` | Build | Install Git and open a new window |
| `<tool> was not found on PATH.` (`git` or `python`) | Export, Sync | Install Git, or Python 3.12 or later, and open a new window |
| `<root> is not a Git checkout.` | Build, Sync | Run from a clone, not a downloaded archive |
| `The checkout has local changes; commit, stash or discard them first:` and the list | Build, Sync | `git status --short` must print nothing |
| `<file> already exists; it is never replaced. Move it or choose another destination.` | Build | Move the old workbook, or pass `-Destination` |
| `<record> already exists; it is never replaced.` | Build | Move the old `.build.txt` |
| `The destination must end in .xlsm: <path>` | Build | Use an `.xlsm` path |
| `Inside the checkout, build only under build\ or test-results\, which Git ignores: <path>` | Build | Build under `build\` or outside the checkout |
| `The destination folder does not exist: <folder>` | Build | Create it |
| `<workbook> is open in Excel or another program and may hold unsaved changes; save and close it first.` | Sync | Close it in every Excel window |
| `<workbook> is open in Excel or another program; save and close it first, since unsaved changes would not be exported.` | Export | As above |
| `<workbook> is read-only; clear its read-only attribute first.` | Sync | The export accepts a read-only file, the synchronisation does not |
| `<workbook> is not an .xlsm workbook.` / `<workbook> does not exist.` | Export, Sync | Check the path |
| `Inside the checkout, synchronise only workbooks under build\ or test-results\: <path>` | Sync | Move the workbook |
| A message from `vba_sync.py identify` | Export, Sync | The file lacks a sheet of the template or has no VBA project: it is not a K-CVA prototype workbook |
| `<folder> exists and is not empty.` | Export | Choose a new or empty `-OutDir` |
| `A synchronisation of this workbook started this second; run it again.` | Sync | Run it again |

### Failures (exit 1)

| Message | Cause | Fix |
| --- | --- | --- |
| `Excel blocks access to the VBA project. Turn on "Trust access to the VBA project object model" (Excel, Options, Trust Center, Macro Settings), then build again; this script changes no security setting.` | VBA project access is off | Turn it on as the message says; turn it off afterwards if your policy asks |
| `Desktop Excel is not installed or not registered for automation: …` | No desktop Excel, or a broken registration | Install or repair desktop Excel |
| `README has <n> buttons named CVA_Button_*, not 4.` and similar | `InstallButtons` did not create the expected buttons | Check that the template and `M_Main` are those of the commit |
| `TestCatalogue rows not PASS: <rows>.` | A prototype case failed in this build | Look at TestCatalogue in an export or a manual build; the source should not fail at a commit that passed before |
| `M_Main.RunCVA_Silent returned: FAILED: <message>` | The sample portfolio did not run | The message is the Checks message above |
| `The sample portfolio gives <n>.` | The sample portfolio differs from 553046.9653865349 by more than 1E-06 | The template's inputs or the core differ from the prototype's |

A failed build deletes its partial workbook and still writes the record,
which names the failed step. A failed synchronisation leaves the workbook as
it was or restores it from `<stem>.pre-vba-sync.<timestamp>.xlsm`; if the
record says `NOT restored`, copy that file back yourself
([Building and Synchronising](Building-and-Synchronising#-rolling-back)).
`RESULT=DRIFT` from the export is not an error: it reports a workbook that
differs from the commit.

### Repository checks

`python tools/check_repository.py` prints one `PASS` or `FAIL` line per gate
and ends with a line saying Excel was not run. A `FAIL` prints the gate's
log; untracked files are not checked, so stage new files first. See
[Development and Governance](Development-and-Governance).

---

## 🔗 Related

- [Inputs](Inputs) — every column and its rule
- [Outputs and Checks](Outputs-and-Checks) — what a successful run writes
- [Building and Synchronising](Building-and-Synchronising) — the scripts in full
- [Test Catalogue](Test-Catalogue) — the 12 invalid-input cases
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
