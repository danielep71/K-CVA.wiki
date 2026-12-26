# 🔄 Building and Synchronising

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Host](https://img.shields.io/badge/Host-Windows_Excel_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](Building-and-Synchronising)
[![Acceptance](https://img.shields.io/badge/Sync_acceptance-14_checks-2ea44f?style=flat-square)](Validation-Approach)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md › Building and synchronising the workbook](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#building-and-synchronising-the-workbook) and the [porting record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md#synchronising-vba-with-a-workbook) govern; where this page differs, the repository wins.

How to build the prototype workbook from a commit, tell whether a workbook is
current, bring a workbook to a commit while keeping its sheets, write
changes made in Excel back into the source, and roll back. Four PowerShell
scripts in `tools\` do this on a Windows host with desktop Excel; one
Python module, `tools/vba_sync.py`, holds their comparison rules and is
tested without Excel. None of them changes a calculation: a workbook built
or synchronised from a commit computes what that commit computes.

**Status on 2026-12-26:** no version, tag or workbook has been released;
there is nothing to download, so a workbook is always built from source.
Milestone v0.2.0 *Prototype setup* closed on 2026-12-26 after the maintainer
ran these scripts in Excel (#181, #182, and a clean-checkout run for the
closeout). The prototype they build stays **unvalidated**. The open milestone
is v0.3.0 *Workbook alignment*, whose layout changes these scripts will
follow ([#245](https://github.com/danielep71/K-CVA/issues/245)).

---

## 🧭 The scripts at a glance

| Script | Launcher | Does | Writes |
| --- | --- | --- | --- |
| `Build-CVA.ps1` | `tools\Build-CVA.cmd` | Builds a new `.xlsm` from the template and the source of a clean checkout, compiles it, checks the buttons and runs the prototype's checks | `build\K-CVA_Prototype-<sha7>.xlsm` and its `.build.txt` record |
| `Export-KCVA-VBA.ps1` | `tools\Export-KCVA-VBA.cmd` | Exports a workbook's VBA read-only and reports how it differs from the checked-out commit; with `-WriteSource`, writes the changed components into the source tree | An export folder with `export-manifest.json` and `drift.txt` |
| `Sync-KCVA-VBA.ps1` | `tools\Sync-KCVA-VBA.cmd` | Brings a workbook's VBA to the source of a clean checkout, keeping its sheets and inputs | The workbook, and `<stem>.vba-sync-<timestamp>.txt` beside it |
| `Test-KCVA-VbaSync.ps1` | — | Runs the acceptance scenarios of #182 in Excel | `test-results\vba-sync-<sha7>-<timestamp>\` with `summary.txt` |

The `.cmd` launchers keep the window open; the `.ps1` scripts take the same
arguments, for example
`powershell -NoProfile -ExecutionPolicy Bypass -File tools\Build-CVA.ps1`.
`Export` and `Sync` share the module `tools\KCVA-Vba.psm1`.

Every script prints its outcome and exits with:

| Exit | Meaning |
| --- | --- |
| **0** | Done |
| **1** | Failed, or drift found |
| **2** | **Refused**, nothing changed |

---

## ✅ Prerequisites

| Prerequisite | Why |
| --- | --- |
| Windows desktop Excel, 64-bit | The scripts drive Excel through COM. Excel for the web, Mac or mobile cannot build or run the workbook |
| *Trust access to the VBA project object model* on (**File → Options → Trust Center → Trust Center Settings → Macro Settings**) | Importing and exporting VBA through COM needs it. The scripts never change it, nor the macro-security level; turn it off again afterwards if your policy asks. Using a built workbook does not need it |
| Git and Python 3.12 or later on `PATH`; Windows PowerShell 5.1 | The scripts read the source from Git and call `tools/vba_sync.py` and `tools/check_build_evidence.py` |
| A clean checkout of the commit to build from or compare with: `git status --short` prints nothing | The build and the synchronisation refuse local changes, so the result is exactly that commit's source |
| The workbook closed in every Excel window | A workbook open in Excel may hold unsaved changes; the scripts refuse it |

Use a Git checkout, not a downloaded archive: `.gitattributes` gives the VBA
files their CRLF line ends only on checkout.

---

## 📜 Source authority

The source tree at a commit is authoritative: the `.bas` and `.cls` files
that [`tools/vba-projects.json`](https://github.com/danielep71/K-CVA/blob/main/tools/vba-projects.json)
lists, and the template `src/workbook/CVA_Template.xlsx`. A workbook is a
build output. It is never committed, and a change made in a workbook is not
part of K-CVA until it has been exported, reviewed and merged. The template
holds the sheets and no VBA; the VBA comes only from the source files.

### The prototype configuration

`tools/vba-projects.json` has one configuration, `prototype`:

| Key | Value |
| --- | --- |
| `template` | `src/workbook/CVA_Template.xlsx` |
| `modules`, imported in this order | `src/core/CORE_BACVA.bas`, `src/modules/CVA_Functions.bas`, `src/workbook/M_Main.bas`, `tests/modules/TEST_Prototype.bas` |
| `document_modules` | `src/workbook/ThisWorkbook.cls` |
| `buttons` | Sheet `README`, shapes named `CVA_Button_*`, calling `RunCVA`, `ValidateInputs`, `ClearOutputs`, `RunPrototypeTests` |

The `prototype-layout` gate checks this file: each path is tracked and in
its home, each component listed once with a distinct `VB_Name`, each button
macro a public `Sub` of a listed module, and every component under `src/`
in a configuration, so no build leaves one out. The harness modules
`TEST_Harness` and `TEST_Examples` are not part of it.

---

## 🏗️ Building a workbook

```text
git switch --detach <commit>
git status --short
tools\Build-CVA.cmd
python tools\check_build_evidence.py build\K-CVA_Prototype-<sha7>.build.txt
```

The build writes `build\K-CVA_Prototype-<sha7>.xlsm`, named after the commit,
or the `.xlsm` given with `-Destination`. It never replaces a file.

### Refusals (exit 2, nothing created)

- Git is missing, or the folder is not a Git checkout;
- the checkout has local changes to tracked files;
- `vba-projects.json` has no `prototype` configuration, a listed file does
  not exist, or the configuration does not list exactly one document module,
  `ThisWorkbook.cls`;
- the destination does not end in `.xlsm`, already exists, or its record
  already exists;
- the destination is inside the checkout but outside `build\` and
  `test-results\` (both ignored by Git), or its folder does not exist.

### Steps

| Step | Name in the record | What happens |
| --- | --- | --- |
| 1 | `start-excel` | Starts Excel through COM |
| 2 | `open-template` | Opens the template read-only; it is not changed |
| 3 | `save-as` | Saves it at the destination as `.xlsm` |
| 4 | `import` | Imports the listed standard modules |
| 5 | `thisworkbook` | Replaces the code of `ThisWorkbook` with the body of `src\workbook\ThisWorkbook.cls`; it is never imported as a separate class |
| 6 | `compile` | **Debug → Compile VBAProject** |
| 7 | `buttons` | Runs `M_Main.InstallButtons` and checks each listed button: it exists, its `OnAction` calls the listed macro of this workbook, and that macro exists in the project |
| 8 | `prototype-assertions` | Runs `TEST_Prototype.RunPrototypeTests`; TestCatalogue rows 7 to 28 must read `PASS` |
| 9 | `demo` | Runs `M_Main.RunCVA_Silent` on the sample portfolio; it must return `OK` and `Results!E10` must equal 553046.9653865349 within 0.000001 |
| 10 | `save` | Saves the workbook |

Steps 8 and 9 are the checks kept from the prototype, recorded apart from
the build steps: smoke checks, not numerical validation
([Test Catalogue](Test-Catalogue#-how-the-build-runs-the-cases)).

When a step fails, the workbook is closed without saving and **deleted**,
Excel is closed, the record names the step, and the exit code is 1. If
VBA project access is off, the import step fails and says so.
`-SimulateFailure <step>` makes one step fail as it starts, to show the
failure path; the record marks the run as simulated.

### The record

`<destination stem>.build.txt` is written beside the workbook whether the
build passes or fails. It holds the source commit and whether the checkout
was clean, the Git blob id and SHA-256 of the manifest, the template and
every imported file, Excel's build and bitness, Windows, one result per
step, the `build` and `prototype_checks` summaries and the `outcome`.
`check_build_evidence.py` checks it against the commit without Excel and
prints `build-record: PASS` or its findings
([Validation Approach](Validation-Approach#-the-build-record-and-its-check)).

---

## 🔍 Is a workbook current?

The name and the build record say which commit a workbook was built from,
not what it holds now: it may have been edited in Excel since. To see what
it holds, export it against a commit:

```text
git switch --detach <commit>
tools\Export-KCVA-VBA.cmd -WorkbookPath <workbook>
```

The export:

1. **Refuses** (exit 2) a workbook that is missing, not an `.xlsm`, open in
   Excel or another program (its unsaved changes would not be exported), or
   not a workbook of the configuration (it lacks a sheet of the template or a
   VBA project), and an output folder that exists and is not empty. A
   **read-only** workbook is accepted, since nothing is written to it.
2. Opens the workbook read-only in a new Excel instance that runs no macro
   and no event, exports every component (standard, class and document
   modules, forms) with `export-manifest.json`, and closes it. The workbook's
   SHA-256 must be the same before and after.
3. Runs `tools/vba_sync.py drift` and saves the report as `drift.txt` in the
   export folder, by default `test-results\vba-export-<workbook stem>-<timestamp>\`
   (`-OutDir` chooses another, new or empty).

The report names `source_commit` and whether the checkout is clean, the
workbook's name, SHA-256 and code name, then:

| Result | Exit | Meaning |
| --- | --- | --- |
| `RESULT=MATCH` | 0 | Its VBA equals that commit's source |
| `RESULT=DRIFT` | 1 | Components `added=` in the workbook, `removed=` from it or `changed=`, with the first differing line of each |
| `RESULT=WRITTEN` | 0 | With `-WriteSource`: the changed components were written into the source tree |
| `REFUSED` | 2 | See step 1 |

**Stale or edited?** Export the workbook against the commit its build record
names, then against the current one:

| Against its own commit | Against the current commit | The workbook is |
| --- | --- | --- |
| `MATCH` | `DRIFT` | **Stale**: rebuild or synchronise it |
| `DRIFT` | — | **Edited in Excel**: those edits are lost on synchronisation unless exported first |

Only VBA is compared: sheet contents and inputs are not.

### Writing Excel edits back (`-WriteSource`)

With `-WriteSource`, each changed component of the configuration is written
into the working tree, in CRLF and ASCII; a document module keeps its source
header. The export refuses, writing nothing, when one of those files has
local changes. Components that differ only in letter case, components the
configuration does not list and components missing from the workbook are
reported, never written or deleted. Do this in a clean checkout on a task
branch, then review and commit as any other change.

---

## 🔁 Synchronising a workbook

To keep a workbook's sheets and inputs while giving it a commit's VBA, close
it, check out the target commit cleanly and run:

```text
tools\Sync-KCVA-VBA.cmd -WorkbookPath <workbook>
```

### Refusals (exit 2, nothing changed)

Git or Python missing; local changes in the checkout; the workbook missing
or not an `.xlsm`; inside the checkout but outside `build\` and
`test-results\`; **read-only**; open in Excel or another program; not a
workbook of the configuration; a synchronisation of the same workbook
started in the same second.

### What it does

1. Copies the workbook to `<stem>.pre-vba-sync.<timestamp>.xlsm` beside it.
2. Opens it in a new Excel instance that runs no macro and no event, and
   refuses if Excel opens it read-only. Exports every component and plans
   with `tools/vba_sync.py plan`:

   | Component | Plan |
   | --- | --- |
   | In the source, missing from the workbook | **import** |
   | In both, different | **replace** |
   | In both, equal | **unchanged** |
   | `ThisWorkbook.cls` | Replaces the code of the workbook's **own** document module, whatever its code name |
   | In the workbook only, not listed | **keep**; removed only with `-RemoveUnlisted` (never a document module) |
   | Type differs from its source | **Refused** |

3. When nothing differs, closes the workbook without saving: the file is not
   written and its SHA-256 is unchanged.
4. Otherwise applies the plan, checks that no sheet was added, removed or
   renamed, compiles, exports again and verifies with `vba_sync.py verify`
   that every component of the configuration equals its source, kept
   components are unchanged and nothing else appeared, then saves.

| Outcome | Exit | The workbook |
| --- | --- | --- |
| `SYNCHRONISED` | 0 | Saved with the commit's VBA; the copy is removed |
| `NO_CHANGE` | 0 | Already matched; not written |
| `FAIL` | 1 | As it was: closed without saving, or restored from the copy, which is kept with the record |
| `REFUSED` | 2 | Untouched; the reason is printed |

The record `<stem>.vba-sync-<timestamp>.txt` holds the source commit, the
workbook's path, code name and SHA-256 before and after, the components
added, changed, removed, kept and unchanged, one result per step and the
outcome. The exports and the plan of a failed run are kept in a folder the
record names. `-SimulateFailure` makes one step (`open`, `export`, `plan`,
`apply`, `compile`, `verify` or `save`) fail once its work is done, to show
the recovery.

### Choosing how to update

- **Rebuild** when the workbook holds nothing worth keeping: build from the
  new commit. The old file is untouched; inputs typed into it must be
  entered again.
- **Keep edits made in Excel** by exporting them first with `-WriteSource`.
- **Synchronise in place** to keep the sheets and their inputs.

---

## ⏪ Rolling back

- **After a failure** the workbook is already as it was; the record says
  `workbook_state=unchanged` or `restored from the copy`. If it ever says
  `NOT restored`, copy the kept `<stem>.pre-vba-sync.<timestamp>.xlsm` back
  over the workbook.
- **After a success** the synchronisation removes its copy. To be able to
  return to the workbook as it was, copy it yourself first. To return to an
  earlier source, check out that commit and synchronise again, or build from
  it.
- A built workbook is never overwritten, so an earlier build stays as it was.

---

## 📏 Comparison rules (`tools/vba_sync.py`)

`vba_sync.py` never runs Excel. It reads the expected components of the
configuration from Git **at the commit**, never from the working tree, and
has four subcommands: `identify`, `plan`, `verify` and `drift`.

- **Identity.** A workbook is refused when it is not an `.xlsm`, has no VBA
  project, or lacks a sheet of the configuration's template at the commit.
  Extra sheets are reported, not refused.
- **Ignored differences.** Line endings and trailing blank lines; the letter
  case of code outside string literals and comments, since the VBE re-cases
  identifiers across a project (such lines are counted as re-cased).
- **Document modules.** The `VERSION`/`BEGIN`/`END` block and the attributes
  are not compared: Excel writes them, and a synchronisation replaces only
  the code. A document module whose code is empty or only `Option Explicit`
  holds nothing to compare. The source `ThisWorkbook.cls` stands for the
  workbook's own document module, whatever code name Excel gave it.

`tools/test_vba_sync.py` tests these rules, the planning, the verification
and the write-back, without Excel, in every repository check.

---

## 🧪 The acceptance scenarios

```text
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Test-KCVA-VbaSync.ps1
```

From a clean checkout, on a host with Excel, Git and Python, it writes every
workbook, record and log to `test-results\vba-sync-<sha7>-<timestamp>\`:

| # | Scenario | Passes when |
| --- | --- | --- |
| 1 | build | `Build-CVA.ps1` builds `K-CVA.xlsm` there |
| 2 | round-trip | The export finds no drift (`RESULT=MATCH`) |
| 3 | no-op | The synchronisation changes nothing (`NO_CHANGE`) and the SHA-256 is unchanged |
| 4 | drift | A line added to `M_Main` and a module `M_User` added in Excel are reported as `changed=M_Main` and `added=M_User` |
| 5 | recovery | A synchronisation failing after its compile step, and one failing after its save, leave the workbook as it was, the second by restoring it from its copy |
| 6 | sync | The synchronisation replaces `M_Main` and keeps `M_User`; a second one changes nothing |
| 7 | remove-unlisted | `-RemoveUnlisted` removes `M_User` and the export then matches the commit |
| 8 | calculations | The synchronised workbook holds, cell for cell, formulas and values, the sheets of the workbook as built, whose prototype checks the build ran in step 1 |
| 9 | wrong-workbook | A workbook without the template's sheets is refused by both scripts, and nothing is written |
| 10 | open-workbook | A workbook open in another Excel instance is refused |
| 11 | read-only | A read-only copy is exported (`RESULT=MATCH`) and refused by the synchronisation, unchanged |
| 12 | write-source | A change made in Excel is written back into `src\workbook\M_Main.bas` with `-WriteSource`; local changes to that file are refused; the file is restored afterwards |

`summary.txt` lists one `PASS` or `FAIL` per check; the 12 scenarios give 14
checks, since recovery records `recovery-before-save` and
`recovery-after-save`, and sync records `sync` and `idempotence`. Exit code 0 when every check
passed, 1 otherwise, 2 when refused before starting. Scenario 8 does not run
the prototype's macros again: Excel's macro settings may disable macros in a
workbook opened from disk, and the scripts change no security setting.

The latest recorded run is the v0.2.0 closeout on commit `8af3176`: all 14
checks PASS, 1385 cells on 14 sheets equal
([Validation Approach](Validation-Approach#the-closeout-demonstration)).

---

## 🛠️ Without the scripts

If a policy blocks PowerShell or automatic import, build by hand as
[docs/prototype/START-HERE.txt](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/START-HERE.txt)
describes: save the template as an `.xlsm`, import the `.bas` files under
`src` and `tests/modules/TEST_Prototype.bas`, paste the code of
`src/workbook/ThisWorkbook.cls` from `Option Explicit` onwards into the
existing `ThisWorkbook` module (do not import it as a class), compile, run
`M_Main.InstallButtons`, then **Run tests** (all 22 should pass) and **Run
CVA**. Manual import needs no VBA project access. Such a workbook has no
build record. See [Getting Started](Getting-Started).

---

## 🔗 Related

- [Getting Started](Getting-Started) — the first build and run
- [Validation Approach](Validation-Approach) — the build record, its check and the recorded runs
- [Test Catalogue](Test-Catalogue) — the cases the build runs
- [Troubleshooting](Troubleshooting) — refusals and failures
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
