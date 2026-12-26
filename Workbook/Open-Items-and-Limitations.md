# 🚧 Open Items and Limitations

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Release](https://img.shields.io/badge/Release-none-6e7781?style=flat-square)](Open-Items-and-Limitations)
[![Milestone](https://img.shields.io/badge/Open_milestone-v0.3.0_Workbook_alignment-1f6feb?style=flat-square)](https://github.com/danielep71/K-CVA/milestone/3)
[![Snapshot](https://img.shields.io/badge/Snapshot-2026--12--26-1f3a5f?style=flat-square)](Open-Items-and-Limitations)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** The [README](https://github.com/danielep71/K-CVA/blob/main/README.md#project-status), the [decision register](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md), the [v0.2.0 closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md), the [CHANGELOG](https://github.com/danielep71/K-CVA/blob/main/CHANGELOG.md) and the linked issues govern; issue state can change after this snapshot, and where this page differs, the repository wins.

Where K-CVA stands, milestone by milestone; what the prototype does not do;
what stays the user's responsibility; which decisions are open; and what is
planned next. This page is a dated snapshot: the issues and milestones on
GitHub are the live record.

**Status on 2026-12-26:** **no version, tag or workbook has been released**,
and nothing here should be used to compute capital. Milestone v0.1.0 *Repo
setup* closed on 2026-11-08 and v0.2.0 *Prototype setup* on 2026-12-26. The
BA-CVA prototype in the repository is **unvalidated**: no rule, parameter or
result is numerically or regulatorily validated. The open milestone is
v0.3.0 *Workbook alignment*, due 2027-02-26.

---

## 📍 Status by milestone

| Milestone | State | Due | Closed | Issues | Delivered |
| --- | --- | --- | --- | --- | --- |
| [v0.1.0 - Repo setup](https://github.com/danielep71/K-CVA/milestone/1) | Closed | 2026-11-30 | 2026-11-08 | 43 closed | Repository infrastructure: CI, issue policy, static checks, methodology skeleton and source register, test-case contract, VBA harness, settings and governance |
| [v0.2.0 - Prototype setup](https://github.com/danielep71/K-CVA/milestone/2) | Closed | 2027-01-08 | 2026-12-26 | 14 closed | The prototype ported as delivered, and the tooling that builds, compares and synchronises its workbook |
| [v0.3.0 - Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3) | **Open** | 2027-02-26 | — | 13 open, 1 closed | The workbook template's structure, styles, formats and sheet set |

Closing a milestone, or integrating a release branch into `main`, publishes
nothing ([RELEASING.md](https://github.com/danielep71/K-CVA/blob/main/RELEASING.md#current-status)).
`VERSION` does not exist yet, and every CHANGELOG entry is under
`[Unreleased]`.

### v0.1.0 — Repo setup

Certified on 2026-11-08 for its infrastructure only
([certification record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/certification-2026-11-08.md),
[file audit](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.1.0-file-audit.md)).
The candidate was main `3d75855`; at that time the repository check had 24
gates, all passing. The harness's scaffold run in Excel passed on main
`194e9cd` ([excel-run-194e9cd.md](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/excel-run-194e9cd.md)).
No calculation was certified: the milestone had none.

### v0.2.0 — Prototype setup

Scoped by the maintainer on 2026-11-08 to porting and tooling; closed on
2026-12-26 with its [closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md):

| Issue | Delivered |
| --- | --- |
| [#180](https://github.com/danielep71/K-CVA/issues/180) | Prototype sources, template, tests, intake cases and documents ported into the repository layout, with the original archive, its hashes and the [port record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md) |
| [#181](https://github.com/danielep71/K-CVA/issues/181) | `tools\Build-CVA.cmd`, with its `.build.txt` record and `check_build_evidence.py` |
| [#182](https://github.com/danielep71/K-CVA/issues/182) | `tools\Export-KCVA-VBA.cmd` and `tools\Sync-KCVA-VBA.cmd`: drift reports, write-back, synchronisation with a copy and recovery, and their acceptance scenarios |
| [#183](https://github.com/danielep71/K-CVA/issues/183) | The `prototype-layout` gate; intake fixtures labelled unvalidated |
| [#184](https://github.com/danielep71/K-CVA/issues/184) | The documentation of the ported layout and the workflow, and the closeout record |

Also in the milestone: CI triggers and the sync-review rule (#205, #206),
the identifier lookups of `CORE_BACVA.Calculate` with no result change
(#223), and tooling updates (#220, #226, #229, #239). The closeout run on
commit `8af3176` passed all 14 build and synchronisation checks
([Validation Approach](Validation-Approach#the-closeout-demonstration)).

> v0.2.0 *Prototype setup* delivers the unvalidated prototype, kept traceable
> to its original archive, and the tooling that builds its workbook from a
> commit, reports how a workbook differs from a commit and synchronises one,
> exercised in Excel on the host above. No CVA calculation, regulatory
> interpretation, numerical result or workbook is certified, released or
> implied by closing the milestone. — *closeout scope statement*

### v0.3.0 — Workbook alignment

Aligns the template with a house layout recorded as K-CVA's own contract.
Its scope boundary: **no formula, regulatory parameter or result may
change**; `src/core/CORE_BACVA.bas` stays as it is, and the 22 TestCatalogue
cases and the sample portfolio (553046.9653865349 within 1E-06) must give the
same results. Planned window 2027-01-08 to 2027-02-25.

| Issue | Title | Labels |
| --- | --- | --- |
| [#245](https://github.com/danielep71/K-CVA/issues/245) | Coordinate v0.3.0 alignment of the workbook template with the house layout | repository, P3, blocked |
| [#246](https://github.com/danielep71/K-CVA/issues/246) | Define the workbook layout contract and its template gate | documentation, enhancement, ci, P3 |
| [#247](https://github.com/danielep71/K-CVA/issues/247) | Restructure the template's sheets: Cover, Home, role order and tab colours | enhancement, behavior-change, P3, blocked |
| [#248](https://github.com/danielep71/K-CVA/issues/248) | Apply the common sheet frame and styles to every sheet | enhancement, behavior-change, P3, blocked |
| [#249](https://github.com/danielep71/K-CVA/issues/249) | Align input, parameter and output formats with the reference workbooks | enhancement, behavior-change, P3, blocked |
| [#250](https://github.com/danielep71/K-CVA/issues/250) | Protect the workbook and add the navigation bar | enhancement, behavior-change, P3, blocked |
| [#251](https://github.com/danielep71/K-CVA/issues/251) | Add a K-CVA Ribbon tab for the workbook commands | enhancement, behavior-change, P3, blocked |
| [#252](https://github.com/danielep71/K-CVA/issues/252) | Add CSV import staging sheets for the input tables | enhancement, behavior-change, tests, P3, blocked |
| [#272](https://github.com/danielep71/K-CVA/issues/272) | Add the Dashboard and Reports output sheets | enhancement, behavior-change, P3, blocked |
| [#273](https://github.com/danielep71/K-CVA/issues/273) | Record runs in RunHistory and ResultsHistory | enhancement, behavior-change, tests, P3, blocked |
| [#274](https://github.com/danielep71/K-CVA/issues/274) | Reconcile results with a bank's own figures | enhancement, behavior-change, tests, P3, blocked |
| [#275](https://github.com/danielep71/K-CVA/issues/275) | Add COREP report sheets for CVA risk | enhancement, behavior-change, P3, blocked |
| [#276](https://github.com/danielep71/K-CVA/issues/276) | Add the FormulaTest sheet for the worksheet functions | enhancement, behavior-change, tests, P3, blocked |

#246, the layout contract and its gate, is the one ready to start; the
others wait on it or on each other. The milestone's one closed issue,
[#268](https://github.com/danielep71/K-CVA/issues/268), moved the *Pull
request milestones* workflow from `pull_request_target`, which GitHub now
blocks by default on public repositories, to `pull_request`.

---

## ⚠️ Product limitations

### Validation and hosts

- **No validation.** The prototype's expected values come from its own
  Decimal script by the same author; no `published` or `independent`
  reference exists. The build's checks and the synchronisation's cell
  comparison show only that the workbook computes what its source computes
  ([Validation Approach](Validation-Approach)).
- **One host.** Excel evidence comes from the maintainer's Windows 11
  workstation with 64-bit Excel 16.0. Excel for the web, Mac or mobile and
  32-bit Excel are not supported targets.
- **No CI Excel run.** No gate builds a workbook or compiles or runs VBA;
  the repository check's report says so.
- **Manual workbook checks not recorded**: input-change invalidation, table
  extension, events and reopening
  ([VALIDATION.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md)).
- **Small portfolios.** The contract describes the prototype as intended for
  small review portfolios. The #223 lookup evidence times a generated case
  of 1,000 counterparties and 10,000 netting sets, but no capacity is
  certified.

### Not calculated

From the template's README sheet (*Limits*) and the prototype contract:

| Item | Treatment |
| --- | --- |
| SA-CVA (Article 383) | Not implemented; planned after the BA-CVA (decision M2) |
| Simplified approach (Article 385) | Not selected |
| Eligibility of hedges (Article 386(1)) and scope of transactions (Article 382) | Not determined: the caller confirms them with `Y` in *Eligible* and *In scope* |
| EAD | Not simulated or computed: supplied per netting set, including collateral |
| Effective maturity | Not derived: supplied in years; no Article 162 calculation and no cap applied by the engine |
| FX conversion | None: one reporting currency, every amount already converted |
| Hedge direction | Positive protection-bought notionals only |
| Several positions in one index | Not aggregated: enter one pre-aggregated row per index, with full notional and notional-weighted residual maturity |
| Counterparty rating | No rating or internal-rating mapping: the caller supplies the Table 1 sector and credit quality |
| Bank reconciliation, CSV import | None in the prototype; planned in v0.3.0 (#274, #252) |
| Partial results | None: a run either succeeds completely or fails with no result |

### Prototype implementation choices

The prototype made its own choices on points the repository's methodology
leaves open. They apply to the prototype alone and **close no decision**
([methodology/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md)):
one reporting currency; supplied EAD and maturity; explicit caller
attestations; positive protection-bought hedge notionals; one pre-aggregated
index row; all-or-nothing portfolio failure; strict typed input; no automatic
rating mapping.

### Workbook behaviour to keep in mind

- **Calculation date window.** `Params!E7` must lie between 2025-01-01 and
  2026-12-31. The window is fixed in `M_Main`: from 1 January 2027, a
  calculation date in 2027 is rejected until the code changes.
- **Regulatory constants are fixed in the code.** The values on Params are
  reference information; editing them changes no result.
- **The first error only.** A failed run reports one error on Checks.
- **Results clear on any input edit**, and on Validate inputs and Clear
  outputs.
- **Expected values on TestCatalogue** are typed into the test module; the
  sheet's *Expected* column is display.
- **Forms** (`.frm`/`.frx`) are not part of the configuration and have never
  been exported or synchronised in Excel.

---

## 👤 Inputs that remain the user's responsibility

The engine checks types, codes, keys and sums. It does **not** check that an
input is right:

| Input | The user must make sure that |
| --- | --- |
| Scope | Only netting sets in scope of Article 382 are entered, exemptions applied |
| Classification | Each counterparty's and reference name's sector and credit quality follow Table 1, including any approved internal-rating mapping |
| EAD | It is the counterparty credit risk exposure value of the netting set under Title II, Chapter 6, including collateral, in the reporting currency |
| Effective maturity | It follows Article 162 as modified by Article 384 |
| IMM flag | `Y` only for netting sets under the internal model method, where the discount factor is 1 |
| Hedges | Only eligible hedges under Article 386 are entered, with the correct relationship to the counterparty under Article 386(3)(a) |
| Index hedges | All constituents are listed with weights summing to 1, and positions in the same index are pre-aggregated |
| Currency | Every amount is already in the reporting currency, unscaled |

See [Inputs](Inputs) and [Regulatory Basis](Regulatory-Basis).

---

## ❓ Open decisions

From the [decision register](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md).
M1 to M3 are closed: the EU CRR as amended by CRR3 is the only basis, the full
BA-CVA comes first and SA-CVA after it, and the source versions are
registered. Still open, each to be closed by a reviewed change that records
it in the methodology with its controlling source:

| ID | Open | State |
| --- | --- | --- |
| M4 | Product scope, exemptions, counterparty classifications and aggregation boundaries | Open; to be recorded in the methodology before the affected contracts are implemented |
| M5 | Exposure inputs, netting and collateral treatment | EAD and effective maturity per netting set are supplied, not computed: confirmed on 2026-10-24. Netting-set and collateral assumptions open |
| M6 | Required market data, sensitivities, hedges, mapping and eligibility rules | Open; depends on the selected approach |
| M7 | Output measures, currencies, sign conventions, rounding, tolerances and error policy | Test tolerances and comparison rules accepted on 2026-10-24, with no intermediate rounding. Output measures, sign conventions and the facade's error policy open |

The input and output contract of the registered format waits on these
decisions; until it exists only `illustrative-` test cases can be added.

---

## 🧾 Known limitations recorded in the CHANGELOG

The CHANGELOG's *Known limitations* under `[Unreleased]` record:

- the scaffold host evidence covers only the exact candidate and environment
  of #11; it is not CVA numerical or product certification;
- methodology decisions M4 and M6 are open, and M5 and M7 in part;
- CodeQL scans the Python tooling, the label scripts and the workflows, not
  the VBA source, which it cannot analyse; secret scanning and push
  protection cover GitHub's supported secret patterns only.

The same section still says that there is no calculation, public API or
workbook other than an illustrative format example: it predates the
prototype port. The prototype is the calculation; it is unvalidated.

---

## 🗓️ Deferred requirements

Listed by the v0.2.0 closeout as not completed or certified, to be scheduled
by later issues:

- select the supported regulatory CVA approach and verify eligibility,
  exemptions and required inputs against official sources;
- implement, or remediate, the selected formulas and aggregation, with
  explicit treatment of hedges and risk inputs, and a rule-to-code-to-test
  mapping with source versions and effective dates;
- keep exposure-method outputs, regulatory CVA results and accounting
  valuation apart;
- numerical cases with published or independently derived expected values,
  boundary and invalid-input cases, documented tolerances and provenance, in
  the registered format;
- candidate-bound Excel compilation, execution and restoration evidence,
  including a deliberate failure showing that the tests detect wrong results;
- workbook guidance, reconciliation outputs and release notes that state the
  validated scope;
- SA-CVA, after BA-CVA.

No milestone after v0.3.0 exists yet.

---

## 🔗 Related

- [Validation Approach](Validation-Approach) — evidence classes and the recorded runs
- [Regulatory Basis](Regulatory-Basis) — the decisions and the caller's responsibilities
- [Troubleshooting](Troubleshooting) — the date window and other messages
- [Development and Governance](Development-and-Governance) — milestones, issues and releases
- [Test Catalogue](Test-Catalogue) · [Home](Home)
