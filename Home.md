<div align="center">

# 🏦 K-CVA Wiki

**Regulatory capital for CVA risk under the EU CRR, in Excel VBA**

[![Framework](https://img.shields.io/badge/Framework-EU_CRR3_%C2%B7_Art._384-1f3a5f?style=flat-square)](BA-CVA-Overview)
[![Approach](https://img.shields.io/badge/Approach-BA--CVA_prototype-1f3a5f?style=flat-square)](BA-CVA-Overview)
[![Excel](https://img.shields.io/badge/Excel-Windows_desktop-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](Getting-Started)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)
[![Prototype checks](https://img.shields.io/badge/Prototype_checks-22_cases_%C2%B7_sample_portfolio-0969da?style=flat-square)](Test-Catalogue)
[![Milestone](https://img.shields.io/badge/Next-v0.3.0_Workbook_alignment-1f6feb?style=flat-square)](https://github.com/danielep71/K-CVA/milestone/3)
[![License](https://img.shields.io/badge/License-MPL_2.0-2ea44f?style=flat-square)](https://github.com/danielep71/K-CVA/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/K-CVA) govern: the
> [README](https://github.com/danielep71/K-CVA/blob/main/README.md),
> the [methodology](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md),
> the [decision register](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md)
> and [INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md).
> Where a wiki page differs from them, the repository wins.

K-CVA is intended to calculate the **own funds requirements for credit
valuation adjustment (CVA) risk** under the **EU Capital Requirements
Regulation as amended by CRR3**, from exposure values, effective maturities and
hedges that the user supplies. The first approach is the **basic approach
(BA-CVA)** of Article 384; the **standardised approach (SA-CVA)** follows. The
application is an Excel workbook with reviewable VBA source: no add-in, no DLL,
no installer, and no real portfolio data in the repository. The target is
regulatory CVA capital only; economic and accounting CVA, and the simulation of
exposures, are out of scope.

The repository holds a **BA-CVA prototype**, ported as delivered: a pure VBA
core that implements Article 384(1) to (3), three facade functions, an Excel
adapter, a macro-free template and its own tests. Its workbook is built from
the source of a commit by `tools\Build-CVA.cmd`, which compiles it, runs its
22 test cases and the sample portfolio, and keeps the workbook only if every
step passes. The sample portfolio of two counterparties, a related-name hedge
and an index hedge gives **EUR 553,046.965386535**, recalculated step by step
in the [Worked Example](Worked-Example).

**Status on 2026-12-26: no version, tag or workbook has been released, and
nothing is validated.** Milestone **v0.1.0 — Repo setup** closed on 2026-11-08
with the repository infrastructure certified. Milestone **v0.2.0 — Prototype
setup** closed on 2026-12-26: it ported the prototype and built the tooling
that builds, exports and synchronises its workbook, and the maintainer ran that
tooling in Excel (#181, #182, #184). Those runs show that a workbook computes
what its source computes; they validate no formula, parameter or result, and
nothing here should be used to compute capital. The open milestone is
**v0.3.0 — Workbook alignment**, due 2027-02-26: the template's sheets,
frame, styles and formats, protection, Ribbon, CSV import, summary outputs,
run history, reconciliation, COREP sheets and formula tests
([#245](https://github.com/danielep71/K-CVA/issues/245);
[Open Items and Limitations](Open-Items-and-Limitations)).

---

## ⚖️ Regulation

What the BA-CVA requires, as the prototype implements it, with the CRR references.

| Page | What it covers |
| --- | --- |
| 📐 [BA-CVA Overview](BA-CVA-Overview) | CVA risk, the full and reduced BA-CVA, the formulas, the parameters and the calculation on one page |
| 🧭 [Regulatory Basis](Regulatory-Basis) | The controlling text, the Title VI articles, the approaches, the version in force, scope, the decision register and the validation boundary |
| 📚 [Regulatory Sources](Regulatory-Sources) | The source register (CRR and CRR3), the registered copy and its pages, pending registrations and the reference classes |
| 🛡️ [Risk Weights and Hedges](Risk-Weights-and-Hedges) | Table 1 risk weights and sectors, Table 2 correlations, single-name and index hedges, overhedging and what the user must establish |
| 🧮 [Worked Example](Worked-Example) | The sample portfolio from netting set to capital, and the numerical test cases |

## 🧮 Workbook

How to build, run and check the prototype workbook.

| Page | What it covers |
| --- | --- |
| 🚀 [Getting Started](Getting-Started) | Host, Trust Center, a build from a clean checkout, the manual import route, the first run |
| 🗺️ [Workbook Guide](Workbook-Guide) | The 14 sheets, the README buttons, invalidation on edit, the status messages and the planned layout |
| 📥 [Inputs](Inputs) | Params and the five input tables, column by column, with every input rule |
| 📤 [Outputs and Checks](Outputs-and-Checks) | Results, the four calculation sheets, Checks, the error numbers and the units |
| ⚙️ [How It Works](How-It-Works) | The modules, the run flow, the validation order, the identifier lookups and the error policy |
| 🧾 [Worksheet Functions](Worksheet-Functions) | `CVA_Calculate`, `CVA_Discount` and `CVA_RiskWeight` |
| 🧪 [Test Catalogue](Test-Catalogue) | The 22 prototype cases, the intake fixtures, the reference script and the setup harness |
| ✅ [Validation Approach](Validation-Approach) | Evidence and reference classes, the Excel runs recorded and what none of them shows |
| 🔄 [Building and Synchronising](Building-and-Synchronising) | Build, export with drift report, synchronisation with recovery, the acceptance scenarios and rollback |
| 🛠️ [Troubleshooting](Troubleshooting) | Every input error message, the statuses, build and synchronisation refusals |
| 🚧 [Open Items and Limitations](Open-Items-and-Limitations) | Status by milestone, product limits, open decisions and the v0.3.0 plan |

## 🔗 Repository

How the project is developed and governed.

| Page | What it covers |
| --- | --- |
| 🔗 [Development and Governance](Development-and-Governance) | Branches and pull requests, the repository gates and CI, issues and labels, governance and the key documents |

---

## 📄 Key documents

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/K-CVA/blob/main/README.md) | Purpose, scope, project status and getting started |
| [INSTALLATION.md](https://github.com/danielep71/K-CVA/blob/main/INSTALLATION.md) | Host policy, developer setup, importing VBA, building and synchronising the workbook, the harness and Excel run records |
| [Methodology](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md) | Regulatory basis, approaches, inputs, version applicability, source register, assumptions, open decisions and traceability |
| [Prototype methodology](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md) and [contract](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) | The formulas and the input and output contract of the unvalidated prototype |
| [Test cases](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md) | The numerical test-case contract: fixture format, reference classes, tolerance and completeness |
| [Porting record](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md) and [validation notes](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md) | Provenance of the prototype, every change since intake, and the checks performed and still to do |
| [Decision register](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md) | Architecture and methodology decisions, open and closed |
| [v0.2.0 closeout record](https://github.com/danielep71/K-CVA/blob/main/docs/evidence/v0.2.0-closeout.md) | The Excel evidence of the prototype setup and what remains deferred |
| [CI coverage](https://github.com/danielep71/K-CVA/blob/main/docs/CI.md) | The repository gates and workflows, and what they do not check |
| [CHANGELOG.md](https://github.com/danielep71/K-CVA/blob/main/CHANGELOG.md) | Unreleased changes and the maintenance policy |
| [Issues](https://github.com/danielep71/K-CVA/issues) | Open work by milestone |
