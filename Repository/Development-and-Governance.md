# 🔗 Development and Governance

<p align="center">

[![Section](https://img.shields.io/badge/Section-Repository-0969da?style=flat-square)](Home)
[![Gates](https://img.shields.io/badge/Local_gates-25-2ea44f?style=flat-square)](Development-and-Governance)
[![License](https://img.shields.io/badge/License-MPL_2.0-2ea44f?style=flat-square)](https://github.com/danielep71/K-CVA/blob/main/LICENSE)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/GOVERNANCE.md](https://github.com/danielep71/K-CVA/blob/main/docs/GOVERNANCE.md), [CONTRIBUTING.md](https://github.com/danielep71/K-CVA/blob/main/CONTRIBUTING.md), [docs/CI.md](https://github.com/danielep71/K-CVA/blob/main/docs/CI.md) and [docs/ISSUE_LABELS.md](https://github.com/danielep71/K-CVA/blob/main/docs/ISSUE_LABELS.md) govern; where this page differs, the repository wins.

How K-CVA is developed: the branches and the path a change takes into
`main`, the review rule, the 25 local gates and the GitHub workflows, issue
planning and labels, releases, security, the repository layout, the VBA
house style, and the licence and provenance records. It is for a
contributor or a reviewer; a user who only wants to build and run the
workbook needs [Getting Started](Getting-Started).

**Status on 2026-12-26:** no version, tag or workbook has been released.
Milestone v0.2.0 *Prototype setup* closed on 2026-12-26; the prototype it
ported is **unvalidated**. The active branch is `release/0.1.0`, and the open
milestone is v0.3.0 *Workbook alignment*. Repository CI checks
infrastructure; it does not establish numerical correctness or regulatory
compliance.

---

## 🌿 Branches

| Branch | Role |
| --- | --- |
| `main` | Integrated source; receives release integration pull requests as merge commits |
| `release/0.1.0` | The active integration branch; every task pull request targets it |
| Other `release/X.Y.Z` | Created only by maintainer decision, without a `v` prefix. A release branch does not imply publication |
| `docs/<issue>-<slug>`, `fix/…`, `chore/…`, `test/…` | Task branches cut from the active release branch, deleted after merge |
| `traffic-history` | Data-only branch written by the Traffic history workflow; never a task base, never merged into source branches |

Protected branches change only through pull requests: no direct pushes, and
no GitHub *Update branch* action against `main` or a release branch. Shared
history is never rebased, amended or force-pushed; it is corrected with new
commits.

---

## 🔀 How a change reaches `main`

```text
task branch ──squash PR──▶ release/0.1.0 ──merge-commit PR──▶ main
                                 ▲                              │
                                 └──────── sync PR (merge) ─────┘
```

| Step | Pull request | Merge | Condition |
| --- | --- | --- | --- |
| 1. **Task** | Task branch → `release/0.1.0`, linking its issue (`Refs #<issue>`), with the [template](https://github.com/danielep71/K-CVA/blob/main/.github/pull_request_template.md) and no milestone | **Squash**; the subject ends with the PR number, the body references the issue | Final-head review done, findings resolved, `Repository integrity` green on an up-to-date branch |
| 2. **Integration** | `release/0.1.0` → `main` | **Merge commit** | The maintainer's explicit approval |
| 3. **Sync** | `main` → `release/0.1.0` | **Merge commit** | Opened once checks on the integration commit pass; its file diff is recorded |

No task pull request is merged into the release branch between integration
and sync. If one slips into that window, a recovery branch is cut from
release, `main` is merged into it, and a merge pull request goes back into
release. If `main` receives unrelated commits while release has unique ones,
integration stops until the maintainer records a recovery decision.

The template's sections are *Problem and change*, *Linked issues and
tracking*, *Validation and limitations* and *Review and integration*. Commit
messages use a conventional subject (`docs:`, `fix:`, `test:`, `chore:`) and
a body that says what changed and why, what was validated at that commit with
the commands and results, and what was not, keeping static checks apart from
Excel runs.

---

## 👀 Review of the final head

The repository requires **zero** GitHub approvals, because the sole owner
cannot approve their own pull request. That does not waive review: the
maintainer's review of the final diff and the full head SHA is recorded,
with the checks that actually ran.

- A human-authored pull request gets an automated review when available;
  after any later push a new review is requested for the new head, and every
  finding is fixed or answered. An older review does not cover a new head.
- A bot-authored pull request (Dependabot) needs the maintainer's final-head
  review; authorship is never changed to obtain a review. If review is
  unavailable, the pull request stays open with the blocker recorded.
- A **sync** pull request needs no new automated review when all three hold:
  its head is the integration merge commit; its file diff against the release
  branch is empty; and the integration pull request's final-head review
  covered the same tree. `Repository integrity` must still pass on its head.

---

## 🛡️ Protection

Policy for `main` and `release/**`, declared in
[`.github/repository-settings.json`](https://github.com/danielep71/K-CVA/blob/main/.github/repository-settings.json)
and checked with `python tools/repository_settings.py --check`
([REPOSITORY_SETTINGS.md](https://github.com/danielep71/K-CVA/blob/main/docs/REPOSITORY_SETTINGS.md)):

| Rule | `main` | `release/**` |
| --- | --- | --- |
| Pull request required, conversations resolved | ✓ | ✓ |
| Mandatory approvals | 0 | 0 |
| Merge methods | Merge commit only | Squash or merge |
| Required check | `Repository integrity` from GitHub Actions, branch up to date | Same; only the creation of a release branch is exempt |
| Deletion, force push, bypass | Refused | Refused |

Tags `v*` cannot be updated, deleted or force-pushed. On 2026-10-24 (#13)
GitHub was shown refusing three merges on real pull requests into
`release/0.1.0`: one with a
failing required check, one whose passing run predated the base, and a rebase
merge ([demonstrated enforcement](https://github.com/danielep71/K-CVA/blob/main/docs/GOVERNANCE.md#demonstrated-enforcement)).
A setting is never described as configured until `--check` has read it back.

---

## 🧪 The 25 local gates

```sh
python -m pip install --require-hashes --only-binary=:all: -r tools/requirements.txt
python tools/check_repository.py
```

The same command runs locally and as the CI job **Repository integrity**. It
needs Python 3.12.14, Node.js 24.22.1 and Git (the CI baselines), the
hash-locked packages of `tools/requirements.txt` (PyYAML, markdown-it-py,
Ruff, mypy and their dependencies), and no npm package. The first run
downloads actionlint 1.7.12 and verifies it against
`tools/actionlint-lock.json`. It prints one `PASS` or `FAIL` line per gate,
exits non-zero on any failure, and ends with a line saying that Excel was not
run.

| # | Gate | Checks |
| --- | --- | --- |
| 1 | `node-version` | Node.js runs |
| 2 | `issue-config` | Issue forms and label configuration (`check_issues.py --check-config`) |
| 3 | `python-tests` | Every `tools/test_*.py` unit test |
| 4 | `ruff` | Ruff lint of `tools/` with an explicit rule selection, complexity at most 15 |
| 5 | `mypy` | Strict mypy for Python 3.12 over `tools/` |
| 6 | `label-sync` | Self-test of the label reconciler |
| 7 | `label-drift` | Self-test of the drift detector |
| 8 | `label-evidence` | Node tests of the drift evidence |
| 9 | `test-cases` | Format of the numerical test-case files ([Test Catalogue](Test-Catalogue#-registered-fixture-format)) |
| 10 | `changelog` | CHANGELOG headings, dates, order, link references, and no `VERSION` before a dated release |
| 11 | `vba-source` | Component homes, prefixes, names, ASCII, `Option Explicit` / `Option Private Module`, no `Option Base`, line endings; no committed workbook except the source template |
| 12 | `vba-conditionals` | Every `#If` block evaluates in each modelled host; `PtrSafe` under VBA7 |
| 13 | `vba-jumps` | Every `GoTo`, `GoSub` and `Resume` target is a label of the same procedure |
| 14 | `vba-public-api` | Explicit visibility, no public variables; `src/modules/` matches [PUBLIC_API.txt](https://github.com/danielep71/K-CVA/blob/main/docs/PUBLIC_API.txt) one to one |
| 15 | `vba-dependencies` | The core names no Excel, UI, file, registry or external object; dependency direction core ← facade ← adapter |
| 16 | `prototype-layout` | The port record against the original archive, the intake files byte for byte, `tools/vba-projects.json`, and the paths of the Windows tooling |
| 17–19 | `syntax-labels-drift`, `syntax-labels-sync`, `syntax-test-labels-drift` | `node --check` of each label script |
| 20 | `markdown-links` | Every relative Markdown link and anchor, by GitHub's slug rule |
| 21 | `workflow-rules` | Workflow permissions, timeouts, SHA pins, `persist-credentials: false`, no `pull_request_target`, the shape of the required check |
| 22 | `actionlint-version` | The verified actionlint runs |
| 23 | `workflow-validation` | actionlint on every workflow |
| 24 | `whitespace-committed` | Whitespace errors in all committed content |
| 25 | `whitespace-local` | Whitespace errors in staged and unstaged changes |

Python, Node and JSON syntax is also checked along the way. Logs and a JSON report with the commit, the dirty flag, the SHA-256 of
every tracked file and the tool versions go to `test-results/integrity/`.
Stage new files first: untracked files are not checked.

**Three different checks.** A static pass is not a compilation and not a
validation: compiling needs Excel (**Debug → Compile VBAProject**), and
validation needs registered cases with `published` or `independent` values
([Validation Approach](Validation-Approach)).

---

## ⚙️ GitHub workflows

| Workflow | File | Runs on | Does |
| --- | --- | --- | --- |
| **Repository integrity** | `repository-integrity.yml` | Every pull request, pushes to `main` and `release/**`, manual | The 25 gates; the **required check**; read-only token; evidence kept 30 days |
| **CodeQL** | `codeql.yml` | Pushes and pull requests to `main` and `release/**`, weekly on Sunday, manual | Code scanning of Python, JavaScript and the workflows (`security-extended`); VBA is not supported by CodeQL; not required |
| **External links** | `external-links.yml` | Weekly on Monday, manual | Reports broken http(s) links; not on pull requests, not required |
| **Issue triage** | `issue-triage.yml` | Issue and milestone events, manual | Read-only audit of open issues with `check_issues.py` |
| **Sync issue labels** | `labels-sync.yml` | Pull requests and pushes that change the label catalogue or its scripts, manual | Validates pull requests; reconciles the live labels with `.github/labels.json` after a catalogue change lands on the default branch, or on a manual run there; refuses to delete a label in use |
| **Detect issue-label drift** | `labels-drift.yml` | Daily at 05:17 UTC, pull requests that change the label files (offline fixtures), manual | Reports label drift without changing anything, cross-checked against the reconciler's plan |
| **Pull request milestones** | `pr-milestones.yml` | Pull request events (`pull_request`), daily, a push that changes the workflow, manual | Removes any milestone set on a pull request; a fork's pull request is left to the daily scan (#268) |
| **Traffic history** | `traffic-history.yml` | Daily at 06:17 UTC, manual | Merges views and clones into the `traffic-history` branch ([TRAFFIC.md](https://github.com/danielep71/K-CVA/blob/main/docs/TRAFFIC.md)); analytics, not CI |

The `workflow-rules` gate allows a write scope only to `codeql.yml`
(`security-events`), `labels-sync.yml` (`issues`), `pr-milestones.yml`
(`pull-requests`) and `traffic-history.yml` (`contents`). Every action is
pinned to a full commit SHA.

**Dependabot** opens weekly pull requests for the pinned GitHub Actions and
the hash-locked Python tooling, targeting `release/0.1.0`, labelled `ci` and
`P3`, with no milestone. Nothing merges automatically; each is linked to a
tracking issue, reviewed on its final head and checked against PyPI hashes
for a Python update.

---

## 🏷️ Issues and labels

**Planning rules**, enforced by the Issue triage workflow
([GOVERNANCE.md › Issues](https://github.com/danielep71/K-CVA/blob/main/docs/GOVERNANCE.md#issues-dependencies-and-closure)):

- every issue is assigned to the maintainer, with a milestone and exactly one
  priority;
- an open issue needs an open milestone with a due date, and a
  `Target end date: YYYY-MM-DD (Europe/Rome)` strictly before it; a start
  date is recorded at triage;
- milestones belong to issues only: a milestone set on a pull request is
  removed by the *Pull request milestones* workflow;
- `blocked` is used only while a prerequisite named in the issue's
  *Dependencies* section, or an `External condition:` line, is unresolved;
- an issue is closed as completed only when linked evidence meets its
  acceptance criteria, with a **Resolution** section: the change, the checks
  actually run, and what was not validated.

**Labels** — 20, defined in `.github/labels.json`:

| Group | Labels |
| --- | --- |
| Priority (exactly one) | `P1` (only a confirmed calculation bug, with `bug`), `P2`, `P3` |
| Type | `bug`, `enhancement`, `documentation`, `behavior-change`, `refactor`, `tests`, `ci`, `repository`, `release`, `security` |
| Status and triage | `blocked`, `question`, `help wanted`, `good first issue`, `duplicate`, `invalid`, `wontfix` |

Issue forms: **Bug report**, **Enhancement**, **Documentation** and
**Private security contact**; blank issues are disabled. To audit locally:

```sh
python tools/check_issues.py --input issues.json --repo-name danielep71/K-CVA
```

---

## 📦 Releases

Nothing is versioned, tagged or published unless the maintainer explicitly
decides it ([RELEASING.md](https://github.com/danielep71/K-CVA/blob/main/RELEASING.md)).

| Item | Convention |
| --- | --- |
| Version | Semantic Versioning; `0.y.z` while in initial development |
| `VERSION` | Created in the release-preparation pull request, never before |
| Changelog | Work stays under `[Unreleased]`; preparation moves it to `## [X.Y.Z] - YYYY-MM-DD` |
| Tag | Annotated `vX.Y.Z` on the integration merge commit on `main` |
| Released versions | **None** |

A version may be published only when one exact candidate commit is frozen,
its changelog section is dated, `check_repository.py` and `Repository
integrity` pass on it, its VBA has been imported, compiled and run in Excel
with `check_excel_run.py` passing on that evidence, the annotated tag targets
it, and the checks after publication pass. If the source changes after the
checks, the evidence is produced again for the new candidate.

---

## 🔒 Security and data

- Report a vulnerability privately through GitHub's **private vulnerability
  reporting** on the repository's Security tab, or by the e-mail route in
  [SECURITY.md](https://github.com/danielep71/K-CVA/blob/main/SECURITY.md);
  never in an issue, pull request or commit.
- **Synthetic data only**: never real counterparties, portfolios, exposures,
  ratings, market data, client data, credentials or private workbooks, in a
  fixture, an issue or an attachment. A workbook can hold data outside its
  visible cells, so none is attached.
- Macro and endpoint policy is never weakened to run a workbook.

---

## 🗂️ Repository structure

From [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/K-CVA/blob/main/docs/REPOSITORY_STRUCTURE.md):

| Location | Holds |
| --- | --- |
| `src/core/` | Pure calculation and validation: `CORE_BACVA.bas`. No Excel object model, file access or module-level state |
| `src/modules/` | The public facade: `CVA_Functions.bas`, three functions listed in `docs/PUBLIC_API.txt` |
| `src/workbook/` | The Excel adapter `M_Main.bas`, `ThisWorkbook.cls` and the source template `CVA_Template.xlsx` |
| `src/classes/`, `src/forms/`, `examples/modules/` | Reserved; not created yet |
| `tests/modules/` | `TEST_Harness`, `TEST_Examples`, `TEST_Prototype`, `TEST_BACVALookups` |
| `tests/fixtures/`, `tests/expected/`, `tests/derivations/` | Test cases, expected values and reference scripts; the intake files in `prototype/` subfolders |
| `docs/` | Governance, decisions, CI, labels, settings, house style, structure, API inventory |
| `docs/methodology/` | Regulatory basis, source register with a copy of the CRR extract, test-case contract, prototype methodology |
| `docs/contracts/`, `docs/prototype/`, `docs/evidence/` | Prototype contract; port record and original archive; certification, closeout and run records |
| `tools/` | Repository checks, build, export and synchronisation scripts |
| `test-results/`, `build/` | Disposable output, ignored by Git |

**Dependency direction.** The Excel adapter calls the facade, which
validates and delegates to the core. The core never calls the facade or the
host. Workbook code maps cells to facade inputs and contains no regulatory
formula. Python is never called by the workbook, and repository tooling is
not a second calculation engine (decision A2).

---

## ✍️ VBA house style

[docs/VBA_HOUSE_STYLE.md](https://github.com/danielep71/K-CVA/blob/main/docs/VBA_HOUSE_STYLE.md),
in brief:

| Topic | Rule |
| --- | --- |
| Names | `CORE_` core modules, `CVA_` facade, `C` classes, `M_` adapters, `ThisWorkbook`/`sh` document modules, `frm` forms, `TEST_` tests, `Example` examples; `VB_Name` equals the file name |
| Options | `Option Explicit` everywhere; `Option Private Module` in core and test modules; never `Option Base` |
| Visibility | Private unless another component calls it; only `PUBLIC_API.txt` is the supported API |
| Contracts | Each procedure documents PURPOSE, INPUTS, RETURNS, ERROR POLICY, DEPENDENCIES, STATE OWNERSHIP and REFERENCE where applicable, with an UPDATED date |
| Types and units | `Double` for amounts and proportions, `Long` for counts, `String` for identifiers and currency codes; decimal rates kept apart from basis points; no invented rounding, day count or parameter; no silent conversion of missing input to zero |
| Errors | Named `ERR_` constants in the range `vbObjectError + 2048` to `+4095`; a facade never turns an unexpected failure into a successful-looking amount |
| Source | ASCII, no byte-order mark, stored LF and checked out CRLF; exported source is authoritative, a workbook never is |

The prototype keeps its intake code, so it does not follow every rule; the
static gates check what is mechanical.

---

## 📜 Licence and provenance

K-CVA is licensed under the **Mozilla Public License 2.0**
([LICENSE](https://github.com/danielep71/K-CVA/blob/main/LICENSE)), selected
on 2026-10-24; contributions are accepted under the same licence. Copyright
2026 Daniele Penza and contributors. Third-party material keeps its own
terms; those of the regulatory source copies are recorded in
[docs/methodology/sources/README.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/sources/README.md).

[NOTICE.md](https://github.com/danielep71/K-CVA/blob/main/NOTICE.md) is the
provenance register: for every file or design adapted from another source it
records where it came from, at which revision, under which licence, and what
was changed here. A contributor who adapts outside material records it there
in the same pull request.

---

## 📚 Key documents

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/K-CVA/blob/main/README.md) | Purpose, scope, project status, getting started |
| [INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md) | Host policy, developer setup, import and export, build and synchronisation, the harness, recording an Excel run |
| [CONTRIBUTING.md](https://github.com/danielep71/K-CVA/blob/main/CONTRIBUTING.md) | Reporting a problem, the development workflow, commit messages, source and validation rules |
| [docs/GOVERNANCE.md](https://github.com/danielep71/K-CVA/blob/main/docs/GOVERNANCE.md) | Branches, integration and sync, final-head review, protection, issues |
| [docs/DECISIONS.md](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md) | Scope and architecture decisions A1–A4 and methodology decisions M1–M7 |
| [docs/methodology/README.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md) | Regulatory basis, approaches, inputs, source register, traceability |
| [docs/methodology/TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md) | The numerical test-case format, reference classes and tolerances |
| [docs/CI.md](https://github.com/danielep71/K-CVA/blob/main/docs/CI.md) | The gates, workflow rules, code scanning, dependency updates |
| [docs/ISSUE_LABELS.md](https://github.com/danielep71/K-CVA/blob/main/docs/ISSUE_LABELS.md) | Labels, automation, priorities, dependency syntax, closing issues |
| [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/K-CVA/blob/main/docs/REPOSITORY_STRUCTURE.md) | Placement, dependency direction, public API, contract conventions |
| [docs/VBA_HOUSE_STYLE.md](https://github.com/danielep71/K-CVA/blob/main/docs/VBA_HOUSE_STYLE.md) | VBA naming, contracts, errors, cleanup, encoding |
| [docs/REPOSITORY_SETTINGS.md](https://github.com/danielep71/K-CVA/blob/main/docs/REPOSITORY_SETTINGS.md) | Declared settings and how to check and change them |
| [docs/prototype/PORTING.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md) | The prototype port and every change since |
| [docs/evidence/v0.2.0-closeout.md](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md) | The v0.2.0 evidence index and limits |
| [RELEASING.md](https://github.com/danielep71/K-CVA/blob/main/RELEASING.md), [CHANGELOG.md](https://github.com/danielep71/K-CVA/blob/main/CHANGELOG.md) | Release procedure; changes, all unreleased |
| [SECURITY.md](https://github.com/danielep71/K-CVA/blob/main/SECURITY.md) | Private reporting, scope, data and credentials |
| [NOTICE.md](https://github.com/danielep71/K-CVA/blob/main/NOTICE.md), [LICENSE](https://github.com/danielep71/K-CVA/blob/main/LICENSE) | Provenance; MPL-2.0 |
| [Issues](https://github.com/danielep71/K-CVA/issues), [milestones](https://github.com/danielep71/K-CVA/milestones) | Open work |

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — what each kind of check proves
- [Building and Synchronising](Building-and-Synchronising) — the Windows tooling
- [Test Catalogue](Test-Catalogue) — the tests and the registered format
- [Open Items and Limitations](Open-Items-and-Limitations) — milestones and open decisions
- [Getting Started](Getting-Started) · [Home](Home)
