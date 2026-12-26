# 🚀 Getting Started

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](#-1-supported-host)
[![Checks](https://img.shields.io/badge/Tooling-Python_3.12+-0969da?style=flat-square)](#-2-obtain-an-exact-revision)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md) governs; where this page differs, the repository wins.

This page takes you from a fresh clone to a built prototype workbook that has
run its 22 regression cases and the sample portfolio. There is no released
workbook to download: every workbook is **built** from the macro-free
template `src/workbook/CVA_Template.xlsx` and the exported VBA source of one
commit, by `tools\Build-CVA.cmd` on a Windows host with desktop Excel. A
manual import route exists for hosts where policy blocks PowerShell or
automatic import.

**Status on 2026-12-26:** no version, tag or workbook has been released.
Milestone v0.2.0 (porting and tooling) closed on 2026-12-26; the ported BA-CVA
prototype is **unvalidated**, numerically and regulatorily, and must not be
used to compute capital. Milestone v0.3.0, *Workbook alignment*, is open
([Open Items and Limitations](Open-Items-and-Limitations)).

> ⚠️ VBA runs with your Office permissions. Review the source, follow your
> organisation's macro policy, enable macros only in a workbook you built from
> a commit you have reviewed, and never put **real portfolio data** in the
> repository, issues or pull requests.

---

## 🧭 The route in one table

| Step | What you do | Result |
| --- | --- | --- |
| 1 | Check the host: Windows desktop Excel, 64-bit | A host the scripts can drive through COM |
| 2 | Clone, switch to `release/0.1.0` (or check out the commit you want) and confirm a clean checkout | An exact, recorded source revision |
| 3 | Turn on *Trust access to the VBA project object model* | Excel lets the builder import the VBA |
| 4 | Run `tools\Build-CVA.cmd` | `build\K-CVA_Prototype-<sha7>.xlsm` and its record `build\K-CVA_Prototype-<sha7>.build.txt` |
| 5 | Check the record with `python tools\check_build_evidence.py` | The record matches the commit |
| 6 | Open the workbook, enable macros, press **Run CVA** | BA-CVA of the sample portfolio: 553,046.965386535 EUR |
| 7 | Press **Run tests** | TestCatalogue reads `22 / 22 PASS` |

If PowerShell or automatic import is not allowed, steps 3 to 5 are replaced
by the [manual import route](#-4b-manual-import-route).

---

## 🖥️ 1. Supported host

The intended target is **Microsoft 365 Excel desktop on Windows, 64-bit**
([host policy](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#host-policy)).
Windows 32-bit, older perpetual Excel versions, Excel for Mac, Excel for the
web and mobile Excel are not supported targets; adding one needs a recorded
decision and evidence. Only the default VBA, Excel, OLE Automation and Office
references of the installation are used: before compiling, check
**Tools → References** in the VBA editor for `MISSING` entries.

Tested environments recorded in the repository:

| Environment | Commit | What was run |
| --- | --- | --- |
| Windows 11 Enterprise 25H2, OS build 26200.9711; Excel 16.0 build 20430, 64-bit, VBA7 | `194e9cd` | Compile and scaffold run of the regression harness (#11); no CVA calculation |
| Windows 11 Enterprise 25H2; Excel 16.0.20527.20194, 64-bit, it-IT | `ea57d09` (#181), `0d51ed2` (#182) | The build runs of [#181](https://github.com/danielep71/K-CVA/issues/181) and the 14 export and synchronisation checks of [#182](https://github.com/danielep71/K-CVA/issues/182) |

The v0.2.0 closeout repeated a build and synchronisation from a clean checkout
of `8af3176` on 2026-12-26, with all 14 checks PASS
([closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md)).
None of these runs validates a calculation: the prototype's own checks passing
shows only that the workbook gives the results it was delivered with.

**What you do not need.** The workbook never calls Python: it calculates in
VBA alone. Python 3.12 or later is needed only for the repository tooling the
scripts use (`tools/vba_sync.py`, `tools/check_build_evidence.py`) and for
the repository checks. No add-in, DLL or installer is involved.

---

## 📥 2. Obtain an exact revision

Clone the public repository and record the commit you build from:

```sh
git clone https://github.com/danielep71/K-CVA.git
cd K-CVA
git switch release/0.1.0
git rev-parse HEAD
git status --short
```

`git status --short` must print nothing. Use a **Git checkout**, not a raw
download or a source archive: `.gitattributes` gives the VBA and Windows
scripts CRLF line endings only in a checkout. Do not mix files from different
revisions. To build an older or a specific commit, use
`git switch --detach <commit>` and check again that the checkout is clean.

| Prerequisite | Why |
| --- | --- |
| Windows desktop Excel, 64-bit | The scripts drive Excel through COM |
| Git and Python 3.12 or later on `PATH`; Windows PowerShell 5.1 | The builder reads the source and the commit from Git and records file hashes; the record checker is Python |
| A clean checkout (`git status --short` prints nothing) | The builder refuses local changes to tracked files, so the workbook is exactly that commit's source |
| The destination workbook not already present | A workbook or record is never replaced |

---

## 🔐 3. Trust Center prerequisite

In desktop Excel: **File → Options → Trust Center → Trust Center Settings →
Macro Settings → Trust access to the VBA project object model**.

The builder needs it only to import the VBA source through COM. It never
changes this setting or the macro-security level: when access is off, the
`import` step fails and says so. Ordinary use of a built workbook does not
need it, so you can turn it off again after the build if your policy asks.

---

## 🏗️ 4a. Build with `tools\Build-CVA.cmd`

Close the template if it is open, then double-click `tools\Build-CVA.cmd` or
run it from the repository root:

```text
git status --short
tools\Build-CVA.cmd
python tools\check_build_evidence.py build\K-CVA_Prototype-<sha7>.build.txt
```

`<sha7>` is the first seven characters of the commit. The launcher calls
`tools\Build-CVA.ps1`, passes on any argument (for example
`-Destination C:\Work\K-CVA.xlsm`) and keeps the window open with one of three
endings:

| Exit code | Launcher message | Meaning |
| --- | --- | --- |
| 0 | `PASS: the workbook is built and its record is written beside it.` | Every step passed; the workbook is kept |
| 1 | `NOT PASSED: exit code 1. Send the output above as it is.` | A step failed; the partial workbook is removed and the record names the step |
| 2 | `REFUSED: nothing was built. The reason is above.` | Refused before anything was created: Git missing, local changes, an existing destination or record, or a destination inside the checkout outside `build\` and `test-results\` |

### The steps the builder records

The builder follows the `prototype` configuration of
[`tools/vba-projects.json`](https://github.com/danielep71/K-CVA/blob/main/tools/vba-projects.json):

| Step | Group | What it does |
| --- | --- | --- |
| `start-excel` | build | Starts Excel through COM |
| `open-template` | build | Opens `src/workbook/CVA_Template.xlsx` read-only; the template is not changed |
| `save-as` | build | Saves it at the destination as an `.xlsm` workbook |
| `import` | build | Imports `src/core/CORE_BACVA.bas`, `src/modules/CVA_Functions.bas`, `src/workbook/M_Main.bas` and `tests/modules/TEST_Prototype.bas`, in that order |
| `thisworkbook` | build | Replaces the code of the workbook's own ThisWorkbook module with the body of `src/workbook/ThisWorkbook.cls`; it is never imported as a separate class |
| `compile` | build | Runs **Debug → Compile VBAProject** and fails on a compile error |
| `buttons` | build | Runs `M_Main.InstallButtons` and checks the four `CVA_Button_*` shapes on README: each exists, calls the listed macro of this workbook, and that macro exists |
| `prototype-assertions` | prototype-check | Runs `TEST_Prototype.RunPrototypeTests`; TestCatalogue rows 7 to 28 must all read `PASS` |
| `demo` | prototype-check | Runs `M_Main.RunCVA_Silent`, which must return `OK`, and compares `Results!E10` with 553046.9653865349 within 0.000001 |
| `save` | build | Saves the workbook |

The two `prototype-check` steps are smoke checks kept from the prototype and
are recorded apart from the build steps; the record itself says they are
**not numerical validation or certification**.

### The build record

`<destination stem>.build.txt` (schema `k-cva-build/1`) is written whether the
build passes or fails. It holds the time, `source_commit`, `source_clean=yes`,
the configuration and destination, one `file=` line per file used (the
manifest, the template, each module and ThisWorkbook) with its Git blob id and
SHA-256, Excel's build, bitness and operating system, Windows, one `step=`
line per step with its group, result (`PASS`, `FAIL` or `NOT_RUN`) and detail
(for `prototype-assertions`, for example, `22/22 TestCatalogue rows PASS`),
then `build=`, `prototype_checks=`, `workbook=` (`kept`, `removed` or
`not created`) and `outcome=`. A failed build adds `failed_step=` and
`failure=`.

`python tools\check_build_evidence.py <record>` checks the record against the
commit without Excel. Keep the record with the workbook: it is the only
statement of what the workbook was built from.

---

## ✋ 4b. Manual import route

From [docs/prototype/START-HERE.txt](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/START-HERE.txt),
for hosts where PowerShell or automatic source import is blocked:

1. Open `src/workbook/CVA_Template.xlsx` and **Save As**
   `build/K-CVA_Prototype.xlsm` (Excel Macro-Enabled Workbook).
2. **Alt+F11 → File → Import File**: import every `.bas` file under `src`
   (`CORE_BACVA`, `CVA_Functions`, `M_Main`) and
   `tests/modules/TEST_Prototype.bas`.
3. Open **ThisWorkbook** in the VBA project and paste the source of
   `src/workbook/ThisWorkbook.cls` starting at `Option Explicit`. Do not
   import the `.cls` as a separate class.
4. **Debug → Compile VBAProject**.
5. Run `M_Main.InstallButtons` (Alt+F8 or the Immediate window) to create the
   four buttons on README.
6. Press **Run tests**: all 22 cases should read `PASS`. Press **Run CVA**
   for the sample portfolio.

A workbook built by hand has no build record, and its name does not carry the
commit: write the commit down yourself. To check later what it holds, export
it against a commit ([Building and Synchronising](Building-and-Synchronising)).

---

## ▶️ 5. First run: the sample portfolio

Open `build\K-CVA_Prototype-<sha7>.xlsm` and enable macros after reviewing the
source. The workbook opens with the template's synthetic sample already
entered:

| Table | Rows |
| --- | --- |
| Params | Calculation date 2026-11-08, reporting currency `EUR`, currency confirmation `Y` |
| Counterparties | `BANK` (Bank A, `FIN`, `CQS1_3`) and `TECH` (Technology B, `TECH`, `CQS1_3`) |
| NettingSets | `NS1`: `BANK`, EAD 10,000,000, maturity 3 years, IMM `N`, in scope `Y`; `NS2`: `TECH`, EAD 5,000,000, maturity 2 years, IMM `Y`, in scope `Y` |
| SingleNameHedges | `H1`: on `BANK`, reference `FIN` / `CQS1_3`, maturity 3, notional 2,000,000, `RELATED`, eligible `Y` |
| IndexHedges | `IDX1`: weighted maturity 4, full notional 1,000,000, eligible `Y` |
| IndexConstituents | `IDX1` / `NAME1` `FIN` `CQS1_3` 0.6; `IDX1` / `NAME2` `TECH` `CQS1_3` 0.4 |

The README sheet carries four buttons:

| Button | Macro | What it does |
| --- | --- | --- |
| **Run CVA** | `M_Main.RunCVA` | Clears the outputs, checks Params, calculates and writes Results and the four calculation sheets, then shows Results |
| **Validate inputs** | `M_Main.ValidateInputs` | Clears the outputs and validates the complete input set without writing results, then shows Checks |
| **Clear outputs** | `M_Main.ClearOutputs` | Clears Results, the calculation sheets and Checks |
| **Run tests** | `TEST_Prototype.RunPrototypeTests` | Runs the 22 cases on TestCatalogue against the VBA facade |

Press **Run CVA**. Results should show:

| Results | Value (EUR) |
| --- | --- |
| Unhedged BA-CVA (`E7`) | 675,933.48 |
| Hedged component before DS (`E8`) | 787,822.76 |
| Index hedge offset IH (`E9`) | 96,435.24 |
| BA-CVA own funds requirement (`E10`) | 553,046.97 |

and `C4` reads `CALCULATED - prototype. Review Checks and calculation detail.`
The unrounded requirement is 553,046.965386535; the
[Worked Example](Worked-Example) derives it step by step. These are the
values the prototype was delivered with, checked by an independent decimal
reference of the same method; they are not validated against a published or
third-party benchmark.

---

## 🧪 6. Run the tests

Press **Run tests**. `TEST_Prototype.RunPrototypeTests` runs 22 cases through
`CVA_Functions.CVA_Calculate` on synthetic inputs built in code, so the
portfolio on the input sheets is left unchanged. It writes the actual value
in column F and `PASS` or `FAIL` in column G of TestCatalogue rows 7 to 28;
`G4` counts them (`22 / 22 PASS`). Ten cases compare the capital with an
expected value within an absolute 0.000001; twelve expect the input to be
rejected with error `vbObjectError + 2048`. The cases are described on
[Test Catalogue](Test-Catalogue).

The setup regression harness (`TEST_Harness` and its neutral example suite
`TEST_Examples`) is not part of the prototype workbook; it is imported into a
development workbook as described in
[INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#running-the-harness).

---

## 🔁 After the first run

- **Change an input.** Any edit on Params or an input sheet clears every
  result immediately (`C4` reads `NOT RUN - inputs may have changed.`); press
  **Run CVA** again. See [Workbook Guide](Workbook-Guide).
- **Enter your own synthetic data.** Follow the column rules on
  [Inputs](Inputs); add rows inside the Excel tables, never below them.
- **A run fails.** Results and the calculation sheets stay blank, `C4` reads
  `FAILED - no capital result. See Checks.`, and Checks gives the first error
  ([Troubleshooting](Troubleshooting)).
- **Update to a newer commit.** Rebuild, or synchronise the workbook in place
  with `tools\Sync-KCVA-VBA.cmd` to keep its sheets and inputs
  ([Building and Synchronising](Building-and-Synchronising)).
- **The template's own README text.** The README sheet still carries the
  instructions of the delivered package (extracting a ZIP and a
  `K-CVA_Prototype.xlsm` without a commit in its name); the repository paths
  on this page replace them, as the
  [porting record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md#running-and-acceptance-limits)
  notes.

---

## 🔗 Related

- [Workbook Guide](Workbook-Guide) — the 14 sheets and the four buttons
- [Inputs](Inputs) — what each column accepts
- [Building and Synchronising](Building-and-Synchronising) — export, drift and synchronisation
- [Test Catalogue](Test-Catalogue) — the 22 cases
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
