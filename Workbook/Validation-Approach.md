# ✅ Validation Approach

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Validated rules](https://img.shields.io/badge/Validated_rules-none-b60205?style=flat-square)](Validation-Approach)
[![Excel runs](https://img.shields.io/badge/Excel_runs-build_%C2%B7_sync_%C2%B7_harness-0969da?style=flat-square)](Validation-Approach)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/methodology/TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md), [docs/prototype/VALIDATION.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md), the [v0.2.0 closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md) and [INSTALLATION.md › Recording an Excel run](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#recording-an-excel-run) govern; where this page differs, the repository wins.

What counts as evidence in K-CVA, which kinds exist, what has actually been
run and recorded, and where the boundary lies. The short answer: the
repository has evidence that its **workbook can be built, compared and
synchronised from a commit** on the maintainer's Windows host, and that its
**test harness works**. It has **no evidence that any CVA figure is right**.
No rule is validated, and nothing here should be used to compute capital.

**Status on 2026-12-26:** no version, tag or workbook has been released.
Milestone v0.2.0 *Prototype setup* closed on 2026-12-26 with its
[closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md):
porting and tooling only. The prototype stays **unvalidated**. The open
milestone is v0.3.0 *Workbook alignment*, which changes layout, not results.

---

## 🧭 Three different checks

The repository keeps three kinds of check apart, and a pass of one is never
reported as a pass of another
([docs/CI.md › VBA static checks](https://github.com/danielep71/K-CVA/blob/main/docs/CI.md#vba-static-checks)):

| Check | Where | What it proves | What it does not prove |
| --- | --- | --- | --- |
| **Static checks** | `python tools/check_repository.py`, locally and in CI (25 gates) | The files follow the repository's rules: VBA placement, names, encoding, dependencies, public API, test-case format, prototype layout, links, workflows | That the VBA compiles, runs or computes anything; the report's `excel` field says that Excel was not run |
| **Compilation and execution** | Excel on the intended host: **Debug → Compile VBAProject**, the build, the harness, the synchronisation scenarios | The project compiles and the recorded procedures run as written, on that host and commit | That a result is correct |
| **Numerical validation** | Registered cases with `published` or `independent` expected values, run against the code | A rule computes the documented result | — No such case exists yet |

A skipped or incomplete run is not a pass, whether a check fails to start or
the harness reports `completeness=INCOMPLETE`
([CONTRIBUTING.md](https://github.com/danielep71/K-CVA/blob/main/CONTRIBUTING.md#source-and-validation)).

---

## 🏷️ Reference classes

Every expected value of a registered case carries exactly one class
([TEST_CASES.md › Reference classes](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md#reference-classes)).
Only the first two are numerical-validation references.

| Class | Meaning | Required fields |
| --- | --- | --- |
| `published` | Printed in a registered source, for example a worked example | `source` (a register ID) and an exact `locator`: article, paragraph, table, printed page |
| `independent` | Computed by an external implementation by another author, registered as a source with an ID starting `IMPL-` | `source` (`IMPL-…`), `locator`, `derivation`, `derived_by` (the implementation and its version) |
| `illustrative` | Shows the format or a behaviour; **not** a validated CVA figure | `derivation`: why it exists and how the value was obtained |

- A value derived inside the project, even from a registered text and even by
  a script under `tests/derivations/`, stays `illustrative`.
- Examples are never benchmarks unless their source is registered and the
  value is printed there.
- `reviewed_by` may be `null`: the code and its expected values come from the
  same maintainer, and no independent reviewer is required.

**Where the prototype stands.** Its ten numerical expectations come from its
own Decimal script, written by the same author as the VBA, so at best they
would be `illustrative`. No source with a published BA-CVA figure and no
`IMPL-` implementation is registered in the
[source register](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#source-register).

### When a rule counts as validated

From the [completeness policy](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md#completeness-policy):

- a rule in the traceability table is **validated** only when at least one
  `published` or `independent` case passes for it; `illustrative` cases never
  count;
- each implemented rule also needs at least one `boundary` case, and each
  public input domain at least one `invalid` case;
- a harness run that does not execute every expected case and assertion is
  incomplete, not a pass;
- a release states which rules are validated, under which version of the
  controlling text, and lists every rule implemented but not validated.

The traceability table of the methodology is empty: *None yet*. The
prototype's formulas have not entered it.

---

## 📋 What has been performed on the prototype

[docs/prototype/VALIDATION.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md)
records what was done when the prototype was prepared, on 8 November 2026,
on a host **without Excel**:

| Performed at preparation | Not performed at preparation |
| --- | --- |
| K-CVA's scope, architecture and registered regulatory source inspected | VBA compilation |
| Article 384 formula images (printed pages 611 to 615) and Tables 1 and 2 read | VBA execution |
| 10 numeric expected results generated with 50-digit Decimal and pairwise covariance; 12 invalid-input cases packaged for the VBA engine | A Windows COM build |
| VBA encoding, procedure structure, jump targets and dependency direction checked | Button clicks |
| Workbook tables, input validations, styles and header anchors inspected; every sheet rendered | Excel table extension and `Workbook_SheetChange` events |

So the template starts with blank outputs and all 22 cases `NOT RUN`.
Since then the maintainer has run Excel for the build and the
synchronisation; the rows below say exactly what those runs cover.

---

## 🖥️ Excel runs recorded

All by the maintainer, on Windows desktop Excel. The evidence folders stay
outside Git; the reports are in the issues and pull requests.

| Run | Commit | Host | Result | Recorded in |
| --- | --- | --- | --- | --- |
| Harness scaffold: import, compile, normal, injected-failure and skipped-case runs (#11) | `194e9cd` | Windows 11 Enterprise 25H2, OS build 26200.9711; Excel 16.0 build 20430, 64-bit, VBA7 | `excel-run: PASS`, compile `PASS` | [excel-run-194e9cd.md](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/excel-run-194e9cd.md) |
| Build: normal, existing destination, simulated compile failure, VBA project access off (#181) | `ea57d09` | Windows 11 Enterprise 25H2; Excel 16.0.20527.20194, 64-bit, it-IT | All as expected; the build record passes `check_build_evidence.py` | [#181](https://github.com/danielep71/K-CVA/issues/181) |
| Export and synchronisation acceptance, 13 checks (#182) | `ab9ada4` | As above | All PASS | [#182](https://github.com/danielep71/K-CVA/issues/182) |
| Export and synchronisation acceptance, 14 checks, with read-only workbooks (#182, #254) | `0d51ed2` | As above | All PASS | [#182](https://github.com/danielep71/K-CVA/issues/182) |
| Clean-checkout build and synchronisation for the v0.2.0 closeout (#184) | `8af3176` | The maintainer's workstation; build and Windows version in the build record | `outcome=PASS`, all 14 checks PASS; `build-record: PASS` | [closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md#closeout-demonstration) |
| Identifier lookups, the dictionary version (#223) | — | Excel 16.0.20527.20194, locale it-IT, run of 2026-12-19 | Found the dictionary differs from `StrComp`; led to the sorted lookups | [#223](https://github.com/danielep71/K-CVA/issues/223), [tests/README.md](https://github.com/danielep71/K-CVA/blob/main/tests/README.md#identifier-lookups) |

### The closeout demonstration

Run on 2026-12-26 on the head of the #184 pull request,
`8af317617877a0c95c67119fed57070542eae7dc`:

- the branch was checked out from `origin` and `git status --short` printed
  nothing;
- `tools\Test-KCVA-VbaSync.ps1` built the workbook with `Build-CVA.ps1`, then
  exported and synchronised it, and reported `outcome=PASS` with all 14
  checks PASS: build; round-trip; no-op; drift; recovery before and after
  save; sync and idempotence; remove-unlisted; **calculations**, 1385 cells on
  14 sheets equal to those of the workbook as built, formulas and values;
  refusal of a wrong, an open and a read-only workbook; write-source;
- `python tools\check_build_evidence.py` on that build's record,
  `K-CVA.build.txt`, reported `build-record: PASS` for source commit
  `8af3176`;
- the evidence folder `test-results\vba-sync-8af3176-20261226-144741\` stays
  in the maintainer's clone and is not published.

It shows that the documented build and synchronisation work from a clean
checkout of that commit. Because the build runs the prototype's 22 cases and
the sample portfolio and fails if one of them fails, it also shows that the
VBA engine reproduces the prototype's own expected values on that host. It
validates no CVA calculation.

---

## 🧾 The build record and its check

`tools\Build-CVA.cmd` writes `<destination stem>.build.txt` beside every
workbook it builds, whether the build passes or fails. The record holds the
source commit and whether the checkout was clean, the configuration and
destination, the Git blob id and SHA-256 of the manifest, the template and
every imported file, Excel's build and bitness, Windows, one result per
step (`PASS`, `FAIL` or `NOT_RUN`), the `build` and `prototype_checks`
summaries, what happened to the workbook and the `outcome`.

`python tools/check_build_evidence.py <record>` checks it **without Excel**:

| It checks | Detail |
| --- | --- |
| Source identity | The commit exists, the build ran from a clean checkout, and the record lists exactly the manifest, the template and the components of the configuration at that commit, in order, each with its blob id there and the SHA-256 of its bytes as a checkout holds them (VBA with CRLF) |
| The steps | Every build step and prototype check appears once, in the order the script writes them; they ran in order until the first failure and not after it; `build`, `prototype_checks` and `outcome` agree with them; a failed build names its step and its workbook was not kept |
| The host | Excel build and bitness and the Windows version are recorded whenever Excel started |

It ends with `build-record: PASS` or a list of findings. A PASS proves only
that the record is consistent with the commit; it does not run Excel and
validates no CVA calculation. The steps are listed on
[Building and Synchronising](Building-and-Synchronising).

---

## 🎞️ Recording an Excel run

The evidence that a commit's VBA was imported, compiled and run on a host,
for #11 and every later issue or pull request that cites an Excel run. It
uses the harness's example suite and needs no change to the macro-security
level. Two routes produce the same evidence folder and the same check.

**Automatic.** On the Windows host, with desktop Excel, Git and Python 3.12
or later on `PATH`, in a clean clone at the candidate
(`git switch --detach <commit>`), close Excel and run
`tools\Record-KCVA-ExcelRun.cmd`. It builds
`test-results\K-CVA-excel-run-<sha7>.xlsm`, imports every VBA component the
commit tracks, compiles, runs `TEST_Examples.SaveExampleEvidence`, exports
the modules, writes `host.txt` and runs the check on
`test-results\excel-run-<sha7>\`, saving its report as `check.txt`. If *Trust
access to the VBA project object model* is off, it turns it on for the
current Windows user for the run only and restores it; it stops if a policy
disables it or Excel is already running. It does not yet import forms or
document modules.

**Manual.** Fix the candidate; make an evidence folder with an empty
`exported\`; build a development workbook with `tests/modules/`; compile;
run `TEST_Examples.SaveExampleEvidence "<folder>"`, which saves
`examples.log`, `injected.log` and `skipped.log`; export the modules into
`exported\`; write `host.txt` with `windows=`, `references=` and
`compile=`; then

```sh
python tools/check_excel_run.py <folder> --commit <commit>
```

which must end with `excel-run: PASS`. Copy the report into the issue or pull
request and add a row to
[tested environments](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md#tested-environments).

### What the check verifies

`check_excel_run.py` reads only the folder and the commit. It fails when:

| Finding | Because |
| --- | --- |
| An exported module differs from the commit's file, or one is missing or extra | The workbook was not built from that commit |
| A log is missing, empty, does not end with `RESULT`, holds more than one run, or has a line that is not `KEY=value` | The log is incomplete |
| A record is missing, extra or out of order, or an unexpected `ERROR` is logged | The suite did not run as written |
| The normal run is not `RESULT=PASS`, or its cases and assertions differ from the commit's suite | The run did not pass as written |
| `CLEANUP` is not `PASS` or `RECOVERY` is not `NONE` in any log | Cleanup failed |
| The two failure runs do not end as documented, or fail anything other than their own designated failure | The failure paths did not behave |
| `ENVIRONMENT` lacks a field, differs between logs, or Office is not 64-bit | The host is unknown or not the supported target |
| `host.txt` lacks a field, the references are not exactly the four default ones, or `compile` is not `PASS` | The host record is incomplete |

It cannot see Excel: the compile result, references and Windows build are
the runner's own record. A PASS says the evidence is consistent with the
commit; it validates no CVA calculation. This check is not one of the 25
gates, since it needs a host run.

---

## ⏳ Manual Excel checks not yet recorded

[VALIDATION.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md)
lists eight checks to make in a built workbook. None has been recorded; the
v0.2.0 closeout lists them as not run in Excel.

| # | Check | Expected |
| --- | --- | --- |
| 1 | Edit NS1's EAD | Every earlier capital and detail result disappears at once |
| 2 | Run; then double every EAD and every hedge notional | New figures; capital doubles. Restore the demo afterwards |
| 3 | Insert a netting set inside the table, also after a blank row | It is used; a partly filled row gives `FAILED` and blank capital |
| 4 | Clear both hedge tables and all constituents, and run | Unhedged capital 675933.479943836; restoring the sample hedges gives 553046.965386535 |
| 5 | Validate inputs; Clear outputs | Detail and capital stay blank |
| 6 | Make a duplicate ID, a missing EAD, an unmatched key or weights not summing to 1 | The run fails visibly, without stale results; correct and run again |
| 7 | Save, close and reopen | Buttons work and input-change invalidation still works |
| 8 | Record | Excel version, build and bitness, exact package hash and observed outcomes |

Check 2 is a homogeneity property of the formula, not a validation of its
level: it would pass for a consistently wrong formula too.

---

## 🚧 The boundary

- **No validation.** The prototype's own checks, which the build runs, and
  the cell comparison of the synchronisation runs show that the workbook
  computes what its source computes. They validate no formula, parameter or
  result.
- **One host.** Only the maintainer's Windows workstation was used. Excel
  for the web, Mac or mobile and 32-bit Excel are not supported.
- **Not run in Excel:** the eight manual checks above; forms (`.frm`/`.frx`),
  which the configuration does not hold yet; a host without Excel or Python,
  where the scripts refuse before starting.
- **Static gates are not Excel runs.** `check_repository.py` and CI build no
  workbook and compile or run no VBA, and say so.
- **Deferred to later milestones**, from the closeout record: selecting and
  verifying the approach against official sources; implementing or
  remediating the formulas with a rule-to-code-to-test mapping; registered
  cases with `published` or `independent` values; candidate-bound Excel
  evidence including a deliberate failure that shows the tests detect a
  wrong result; reconciliation outputs and release notes stating the
  validated scope; SA-CVA.

---

## 🔗 Related

- [Test Catalogue](Test-Catalogue) — the 22 cases, the harness and the registered format
- [Building and Synchronising](Building-and-Synchronising) — the build steps and the 14 acceptance checks
- [Regulatory Sources](Regulatory-Sources) — the register a `published` value must cite
- [Open Items and Limitations](Open-Items-and-Limitations) — what remains to be done
- [Development and Governance](Development-and-Governance) — the 25 static gates · [Home](Home)
