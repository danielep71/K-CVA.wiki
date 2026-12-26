# 🧭 Regulatory Basis

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Basis](https://img.shields.io/badge/Basis-EU_CRR_as_amended_by_CRR3-1f3a5f?style=flat-square)](#-controlling-text)
[![From](https://img.shields.io/badge/Applies_from-2025--01--01-0969da?style=flat-square)](#-version-applicability)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md) and the decision register [docs/DECISIONS.md](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md) govern; where this page differs, the repository wins.

This page records on what authority K-CVA calculates: the controlling text
and its provisions, the approaches chosen, the dates a calculation may carry,
what the caller is responsible for, the state of each methodology decision,
and where the validation boundary lies. The formulas themselves are on
[BA-CVA Overview](BA-CVA-Overview); the copies of the texts and their hashes
are on [Regulatory Sources](Regulatory-Sources).

**Status on 2026-12-26:** no version, tag or workbook of K-CVA has been
released. Milestone [v0.2.0 — Prototype setup](https://github.com/danielep71/K-CVA/milestone/2)
closed on 2026-12-26 with the ported BA-CVA prototype and its build and
synchronisation tooling; the prototype is **unvalidated**. The open milestone
is [v0.3.0 — Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3).
The methodology document itself is marked **skeleton only** (status of
2026-10-24): the regulatory basis, the approaches, the version in force and
the source register are recorded, but no formula, parameter, risk weight or
table is transcribed, implemented or validated *by the methodology*. The
prototype, ported later under [#180](https://github.com/danielep71/K-CVA/issues/180),
carries its own transcription in
[PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md),
which the methodology keeps apart and does not adopt.

---

## ⚖️ Controlling text

Decided by the maintainer on 2026-10-24 in
[#8](https://github.com/danielep71/K-CVA/issues/8) (decision **M1**).

| Role | Source | Use |
| --- | --- | --- |
| **Controlling** | Regulation (EU) No 575/2013 (CRR), incorporating the amendments of Regulation (EU) 2024/1623 (CRR3) | The calculation specification. Every implemented rule cites a CRR article and paragraph |

- **One regime.** No other regime is a calculation source. The Basel
  Framework is not registered: the maintainer chose the EU CRR alone. M1
  also says not to mix regimes within a result.
- **EBA products** (regulatory technical standards, guidelines, Q&As) are
  registered with their own role only when a rule relies on one. None is
  registered yet.
- **Legal status.** The consolidated CRR has no legal effect, as its first
  page states; the authentic text is the one published in the Official
  Journal. The copy in the repository is a documentation copy.
- **Product scope.** Regulatory CVA capital only (decision **A1**); economic
  or accounting CVA is out of scope.

---

## 📜 The provisions

Part Three, Title VI, *Own funds requirements for credit valuation adjustment
risk*, as replaced or amended by CRR3 Article 1, points (197) to (202).
Printed pages are those of the registered consolidated text (source ID `CRR`).

| Article | Heading | Pages | Role in K-CVA |
| --- | --- | --- | --- |
| 381 | Meaning of credit valuation adjustment | 580 | Definitions of CVA and CVA risk |
| 382 | Scope | 581 to 583 | Transactions in and out of scope, exemptions; open decision M4 |
| 382a | Approaches for calculating the own funds requirements for CVA risk | 583 to 584 | The standardised (Article 383), basic (Article 384) and simplified (Article 385) approaches, and their combination |
| 383 to 383z | Standardised approach (SA-CVA), its regulatory CVA model, sensitivities, risk weights and correlations | 584 to 611 | Second approach (M2); needs the competent authority's permission (Article 383(1)) |
| 384 | Basic approach (BA-CVA) | 611 to 615 | First approach (M2); implemented, unvalidated, by the prototype |
| 385 | Simplified approach | 615 | Not selected |
| 386 | Eligible hedges | 615 to 616 | Hedges recognised by Articles 383 and 384 |
| 162 | Maturity | 243 to 246 | Effective maturity of a netting set, referenced by Article 384(2) |

Within Article 384, the registered copy places the provisions as follows
(each page number is the one printed at the head of the page):

| Page | What Article 384 prints there |
| --- | --- |
| 611 | Paragraph 1, points (a) and (b), and the ban on combining them; paragraph 2: `BACVA^total = β · BACVA^csr-unhedged + DS_CVA · (1 – β) · BACVA^csr-hedged`, `DS_CVA = 0,65`, `β = 0,25`; the formula images of the hedged and unhedged terms |
| 612 | `α = 1,4`, `ρ = 0,5`; the indices `c`, `NS`, `h`, `I`; `RW_c` from Table 1 and the internal-rating mapping; the effective maturity under Article 162, capped at the longest contractual remaining maturity instead of five years |
| 613 | The exposure value of the netting set; the supervisory discount factor, 1 under Title II, Chapter 6, Section 6, otherwise a formula of the maturity; `r_hc` from Table 2; the maturity, notional, discount factor and risk weight of a single-name hedge; the maturity, full notional and discount factor of an index hedge |
| 614 | The index risk weight (one sector and quality, or a weighted average, times 0,7); Table 1; Table 2 |
| 615 | Paragraph 3 and its formula image; then Article 385 and Article 386(1) |

The formulas are images in the PDF, absent from its text layer, and are read
from the page, not from extracted text.

---

## 🧮 Approaches

Decided by the maintainer on 2026-10-24 in #8 (decision **M2**): the full
basic approach first, then the standardised approach.

| Name used here | CRR | When it applies | Status |
| --- | --- | --- | --- |
| **Full BA-CVA** | Article 384(1), point (a), and paragraph 2 (`BACVA^total`) | The institution includes one or more eligible hedges recognised under Article 386 | Prototype, unvalidated |
| **Reduced BA-CVA** | Article 384(1), point (b), and paragraph 3 (`BACVA^csr-unhedged`) | The institution includes no eligible hedge | Implemented as part of the full one |
| **SA-CVA** | Articles 383 to 383z | Permission of the competent authority | Not started; its scope, the regulatory CVA model of Article 383a and its permission requirements are recorded before any work |
| **Simplified approach** | Article 385 | The conditions of Article 273a | Not selected |

The CRR does not use the words *full* and *reduced*. Because Article 384(2)
defines `BACVA^total` from `BACVA^csr-unhedged`, calculated in accordance with
paragraph 3, implementing the full BA-CVA implements paragraph 3 as well. The
reduced BA-CVA is therefore not delivered as a separate approach, but its
formula is traced and tested as part of the full one.

---

## 📅 Version applicability

A calculation uses the version of the controlling text that applies on its
calculation date; for a test case, its `valuation_date`. An expected result is
accepted only for a regime listed here, and only when its case's
`valuation_date` falls within that row's dates.

| Regime | Source ID | From | To |
| --- | --- | --- | --- |
| `CRR` | `CRR` | 2025-01-01 | (no later version registered) |

**Why 2025-01-01.** CRR3 applies from 1 January 2025 (its Article 2). Of its
points amending Title VI, (197) to (202), only two applied earlier, from
9 July 2024: point (198)(c), adding Article 382(6), and point (201) concerning
Article 383a(4) and (5). Both are mandates for regulatory technical standards,
not calculation rules; Article 384, the BA-CVA (point (202)), applies from
1 January 2025. Calculation dates before 1 January 2025 need the pre-CRR3
Title VI, which is not registered, and are not supported.

**Later amendments.** In the registered consolidated text, the amendment
markers within Title VI are M17 (CRR3), M19 (Regulation (EU) 2024/2987, in
Article 382(4) and (4c), the scope exemptions for intragroup transactions)
and the corrigendum C2. The consolidated text dated 1 January 2027
(version 022.001) differs from the registered one in Title VI only in line
breaks and hyphenation, compared on 2026-10-24; it is not registered.

### 🗓️ The prototype's date window

The workbook's adapter (`M_Main.CheckParameters`) accepts a calculation date
on Params (`AsOfDate`, cell E7) only from **2025-01-01 through 2026-12-31**,
and rejects any other date with error `vbObjectError + 2049` ("Prototype
supports dates from 2025-01-01 through 2026-12-31."). The lower bound matches
the methodology's table; the upper bound is the prototype's own choice, not
an end date of the registered text. On and after 1 January 2027 the
unchanged prototype will refuse a run dated in 2027, although the methodology
records no change to Title VI on that date. The engine itself
(`CORE_BACVA.Calculate`) takes no date.

---

## 👤 Scope and caller responsibilities

The tool does not decide whether a transaction is in scope or a hedge is
eligible. The caller supplies only in-scope netting sets and eligible hedges,
and the prototype makes the caller attest both, row by row.

| Topic | Provision | What the caller supplies or attests | What the prototype checks |
| --- | --- | --- | --- |
| Transaction scope and exemptions | Article 382, including paragraphs 3, 4, 4a and the M19 amendments | Only in-scope netting sets; `InScope = Y` on each | Rejects any netting set whose `InScope` is not `Y` ("Confirm Article 382 scope for every netting set.") |
| Counterparty classification | Article 384, Table 1; internal-rating mapping subject to approval | Sector code and credit-quality bucket per counterparty | That the codes are valid |
| Exposure value | Title II, Chapter 6, Sections 3 to 6, including collateral | EAD per netting set, in the reporting currency (decision **M5**) | Typed number, not negative; zero allowed |
| Effective maturity | Article 162 as modified by Article 384(2): no five-year cap, capped at the longest contractual remaining maturity | Maturity in years per netting set (M5) | Typed number, strictly positive; no cap applied |
| Discount factor method | Article 384(2): 1 under Title II, Chapter 6, Section 6 | `IMM = Y` or `N` per netting set | Y or N only |
| Hedge eligibility | Article 386(1) and (3) | Only eligible hedges; `Eligible = Y` on each | Rejects any hedge whose `Eligible` is not `Y` |
| Hedge relationship | Article 386(3)(a)(i)/(ii)/(iii) | `DIRECT`, `RELATED` or `SECTOR` | Code only |
| Index aggregation | Article 384(2): notional-weighted maturity and full notional of positions in the same index | One pre-aggregated row per index | Index ID unique; constituents weights sum to 1 |
| Currency | — | All amounts already in one reporting currency; `CurrencyConfirmed = Y` on Params | Three upper-case letters; the attestation |

### 📐 Assumptions of the methodology

| Topic | Current position |
| --- | --- |
| Units | Amounts in a stated currency, unscaled; rates, weights and factors as decimals; maturities in years. Test cases follow the same rules |
| Exposure | EAD and effective maturity per netting set are supplied, not computed (M5). The tool takes them as the exposure value and maturity Article 384 defines and does not check how they were calculated |
| Scope and eligibility | The caller supplies only in-scope netting sets (Article 382) and eligible hedges (Article 386); the tool does not apply exemptions or eligibility tests (M4, M6) |
| Supervisory parameters | Taken only from a registered controlling text, recorded with its locator, and never typed in code without a `REFERENCE` |
| Numeric conventions | `Double` arithmetic, no intermediate rounding; tolerances explicit on every expected value |
| Market data | None for the BA-CVA beyond the caller's inputs. The SA-CVA needs sensitivities and market data, decided before SA-CVA work (M6) |

The prototype follows these: its constants are typed in `CORE_BACVA` under a
`REFERENCE` line citing Article 384(1)-(3), printed pages 611 to 615, and it
rounds nothing.

---

## 🗂️ The decision register

The register, [docs/DECISIONS.md](https://github.com/danielep71/K-CVA/blob/main/docs/DECISIONS.md),
was opened for [#3](https://github.com/danielep71/K-CVA/issues/3) on
2026-10-24. The prototype settles none of the open decisions; its own choices
apply to the standalone prototype only.

| ID | Decision | Status |
| --- | --- | --- |
| A1 | Regulatory CVA capital; economic or accounting CVA out of the initial product | Confirmed in #3 |
| A2 | Excel/VBA application; Python only for tooling and independent reference tests; no parallel Python engine | Confirmed in #3 |
| A3 | Exported VBA authoritative, workbook built from source; pure calculation core, public facade, Excel host adapter | Accepted through PR #24 (integrated by PR #28) |
| A4 | Microsoft 365 Excel desktop on Windows, 64-bit, as the intended initial host; no host certified | Host policy from #5; scaffold run for #11 passed on Excel 16.0 build 20430, 64-bit |
| **M1** | EU CRR3 as the regulatory basis; do not mix regimes | **Closed** in #8 on 2026-10-24 |
| **M2** | Full BA-CVA first, then SA-CVA; reduced BA-CVA not a separate deliverable | **Closed** in #8 on 2026-10-24 |
| **M3** | Source versions, applicability dates, permissions, source register | **Closed** in #8: CRR consolidated 26.06.2026, version 021.001, from 2025-01-01 |
| M4 | Product scope, exemptions (Article 382, with Regulation (EU) 2024/2987), counterparty classification for Table 1, aggregation boundaries | **Open** |
| M5 | Exposure inputs, netting and collateral | **Partly decided:** EAD and effective maturity supplied (confirmed in #8); netting-set and collateral assumptions open |
| M6 | Market data, sensitivities, hedges, mapping and eligibility | **Open** |
| M7 | Output measures, currencies, signs, rounding, tolerances, error policy | **Partly decided:** test tolerances and comparison rules accepted in #8; output measures, signs and the facade error policy open |

A methodology decision must identify its owner, dated primary source, exact
provision, applicability, rationale and validation consequences. Closing it
requires a reviewed change to the register and to the affected contracts and
tests. Implementation cannot silently resolve an open decision.

### 🧪 How the prototype fills the open decisions

| Open decision | The prototype's choice |
| --- | --- |
| M4 | Caller-supplied sector and credit-quality codes; `InScope = Y` attestation; no exemption logic |
| M5 | Supplied EAD (zero allowed) and maturity (positive); no cap; `IMM` flag per netting set |
| M6 | Single-name hedges with a caller-chosen relationship; one pre-aggregated row per index with all its constituents; positive protection-bought notionals; `Eligible = Y` attestation |
| M7 | One reporting currency; capital in units of that currency; no rounding; all-or-nothing failure on the first invalid input (`vbObjectError + 2048`) |

---

## 🔗 Traceability

Every implemented rule is to be traced **source → article and paragraph →
effective date → formula → test case**, with rule IDs of the form
`CRR.<article>[.<paragraph>]`, for example `CRR.384.3`. A rule enters the
[traceability table](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#traceability)
when code first implements it, with the formula transcribed from the
registered copy, its printed page, the cases and their validation status.

**The table is empty.** The prototype's code exists, but it entered the
repository as an intake port, not as an implementation reviewed against the
methodology, and no rule has been transcribed, checked and entered. The
formulas the prototype uses are on [BA-CVA Overview](BA-CVA-Overview), with
that caveat.

---

## ✅ Validation boundary

| Layer | What it establishes | What it does not |
| --- | --- | --- |
| Controlling text | The CRR as registered, with its version and dates | That any code follows it |
| Methodology | Which articles apply, what data they need, who supplies it | Any transcribed formula or value |
| Prototype methodology | One reading of Article 384, coded in `CORE_BACVA` | Acceptance: it is kept "for review, not adopted as regulatory or runtime acceptance" |
| Prototype tests (T01–T22) | The engine agrees with the prototype's own Decimal reference and rejects invalid inputs | Regulatory correctness; the reference values are project-derived and `illustrative` |
| Excel runs | The workbook builds, compiles and passes its own checks on the maintainer's host | A calculation |

A rule is **validated** only when at least one `published` or `independent`
case passes for it. `illustrative` cases never count. No registered source
prints a BA-CVA worked example, and no external implementation (`IMPL-`) is
registered, so no rule can be validated yet
([Regulatory Sources](Regulatory-Sources#-reference-classes),
[Validation Approach](Validation-Approach)).

---

## 🔗 Related

- [BA-CVA Overview](BA-CVA-Overview) — the formulas and parameters
- [Regulatory Sources](Regulatory-Sources) — the register, the copy and its hash
- [Risk Weights and Hedges](Risk-Weights-and-Hedges) — Tables 1 and 2, Article 386
- [Inputs](Inputs) — the columns the caller fills
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
