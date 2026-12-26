# 📐 BA-CVA Overview

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Basis](https://img.shields.io/badge/Basis-EU_CRR3_%C2%B7_Article_384-1f3a5f?style=flat-square)](Regulatory-Basis)
[![Approach](https://img.shields.io/badge/Approach-BA--CVA_full_%C2%B7_reduced-0969da?style=flat-square)](#-full-and-reduced-ba-cva)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/methodology/README.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md) and the prototype's [docs/methodology/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md) govern; where this page differs, the repository wins.

This page explains what CVA risk is, what the basic approach (BA-CVA) of the
EU CRR measures, and how the K-CVA prototype calculates it: the two formulas
of Article 384, the quantities they combine, the supervisory parameters and
how the parts fit together. The articles and their versions are on
[Regulatory Basis](Regulatory-Basis); the registered copy of the text is on
[Regulatory Sources](Regulatory-Sources); the risk weights and hedge
correlations are on [Risk Weights and Hedges](Risk-Weights-and-Hedges); the
sample portfolio is worked through number by number on
[Worked Example](Worked-Example).

**Status on 2026-12-26:** no version, tag or workbook of K-CVA has been
released. Milestone [v0.2.0 — Prototype setup](https://github.com/danielep71/K-CVA/milestone/2)
closed on 2026-12-26 with the ported BA-CVA prototype and the tooling that
builds and synchronises its workbook. The prototype is **unvalidated**: no
calculation, parameter or method has been numerically or regulatorily
validated, and nothing in it should be used to compute capital. The open
milestone, [v0.3.0 — Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3),
changes the workbook's layout, not its calculation.

---

## 🧭 What CVA and CVA risk are

The CRR defines both terms in Article 381 (printed page 580 and the top of
page 581 of the registered consolidated text):

| Term | Definition in Article 381 |
| --- | --- |
| **Credit valuation adjustment (CVA)** | An adjustment to the mid-market valuation of the portfolio of transactions with a counterparty. It reflects the current market value of the credit risk of the counterparty to the institution, but not the credit risk of the institution to the counterparty |
| **CVA risk** | The risk of losses arising from changes in the value of CVA, for the portfolio of transactions with a counterparty, due to movements in counterparty credit spread risk factors and in other risk factors embedded in the portfolio |

Part Three, Title VI of the CRR (Articles 381 to 386) sets an own funds
requirement for that risk. Article 382 says which transactions are in scope:
all OTC derivatives, other than credit derivatives recognised to reduce
risk-weighted exposure amounts for credit risk, plus fair-valued securities
financing transactions whose CVA risk is material, minus the exclusions of
paragraphs 3 and 4 (transactions with a qualifying CCP, certain non-financial
and intragroup counterparties and others). K-CVA does not apply Article 382:
the caller supplies only in-scope netting sets
([Regulatory Basis](Regulatory-Basis#-scope-and-caller-responsibilities)).

### 📋 The three approaches

Article 382a(1) (page 583) lists three approaches; an institution chooses
among them under the conditions the article sets.

| Approach | Article | Condition | K-CVA |
| --- | --- | --- | --- |
| **Standardised approach (SA-CVA)** | 383 to 383z | Permission of the competent authority (Article 382a(1), point (a)) | Second approach (decision M2); no work started |
| **Basic approach (BA-CVA)** | 384 | None beyond Article 382a | First approach (M2); the prototype implements it, unvalidated |
| **Simplified approach** | 385 | The conditions of Article 273a(2), or permission under Article 273a(4) | Not selected |

Article 382a(2) forbids combining the simplified approach with either of the
others; paragraph 3 allows a permanent combination of SA-CVA and BA-CVA by
counterparty, by netting set or, under the conditions of paragraph 5, within
one netting set split into hypothetical netting sets. The prototype supports
none of these combinations: every netting set it receives is calculated with
the BA-CVA.

---

## ⚖️ Full and reduced BA-CVA

Article 384(1) (page 611) offers two formulas, which an institution may not
combine:

| Name used in K-CVA | CRR | Used when |
| --- | --- | --- |
| **Full BA-CVA** | Article 384(1), point (a), and paragraph 2: `BACVA^total` | The institution includes one or more eligible hedges recognised under Article 386 |
| **Reduced BA-CVA** | Article 384(1), point (b), and paragraph 3: `BACVA^csr-unhedged` | The institution includes no eligible hedge |

The CRR does not use the words *full* and *reduced*; the methodology uses them
only as names for these two formulas. The reduced formula is a component of
the full one: paragraph 2 defines `BACVA^total` from `BACVA^csr-unhedged`,
which it defines as calculated in accordance with paragraph 3. Implementing
the full BA-CVA therefore implements paragraph 3 as well, and decision M2
does not deliver the reduced BA-CVA as a separate approach
([methodology, approaches](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#approaches)).

In the prototype the choice is made by the data, not by a switch:

- **No hedge rows** (both hedge tables empty): the requirement is
  `K_unhedged`, Article 384(1)(b) and (3).
- **One or more hedge rows** (single-name or index): the requirement is
  `β × K_unhedged + DS × (1 − β) × K_hedged`, Article 384(1)(a) and (2).

An entirely blank hedge table therefore selects the reduced formula; the
template's README sheet says the same ("An empty hedge table selects the
unhedged formula").

---

## 🧮 The formulas as the prototype implements them

The formulas of Article 384 are printed as images on pages 611, 612 and 615
of the registered PDF and are absent from its text layer. The prototype's
author read them from the page images
([PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md));
the repository methodology has **not** yet transcribed or checked them: its
traceability table has no rule
([methodology, traceability](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#traceability)).
What follows is the prototype's reading, as `src/core/CORE_BACVA.bas` codes
it, not an accepted transcription.

### 🧱 Netting sets and counterparties

For each netting set `NS` of counterparty `c`, with exposure value `EAD`,
effective maturity `M` in years and supervisory discount factor `DF`:

```text
DF(M)        = (1 − exp(−0.05 × M)) / (0.05 × M)     for a netting set not under IMM
DF           = 1                                     for a netting set under IMM (Title II, Chapter 6, Section 6)
SCVA(c)      = RW(c) / α × Σ_NS [ M × EAD × DF ]
```

`RW(c)` is the counterparty's Table 1 risk weight, from its sector and credit
quality ([Risk Weights and Hedges](Risk-Weights-and-Hedges)). The CRR sets the
discount factor at 1 for an institution using the internal model method of
Title II, Chapter 6, Section 6 (page 613); the prototype applies it per netting
set, from the `IMM` column of NettingSets. `SCVA(c)` aggregates every netting
set of the counterparty before the portfolio aggregation; the workbook shows
each netting set's contribution `RW × M × EAD × DF / 1.4` on NettingSetCalc.

`Discount` evaluates `DF` with a four-term series, `1 − x/2 + x²/6 − x³/24`
with `x = 0.05 × M`, when `x` is below 1E-05, to avoid cancellation near zero;
a maturity of zero or below is rejected.

### 🛡️ Single-name hedges

For each eligible single-name hedge `h` of counterparty `c`, with residual
maturity `M_h`, notional `N_h`, the Table 1 risk weight `RW_h` of its
reference name and the Table 2 correlation `r_hc`:

```text
H(h)         = RW_h × M_h × N_h × DF(M_h)
SNH(c)       = Σ_h [ r_hc × H(h) ]
HMA(c)       = Σ_h [ (1 − r_hc²) × H(h)² ]
```

`SNH(c)` offsets the counterparty's `SCVA(c)`; `HMA(c)` is the part of each
hedge that the correlation does not let offset, added back as variance. HMA
is in units of currency squared. Single-name hedges always use the
exponential discount factor, whatever the counterparty's netting sets use.

### 📊 Index hedges

For each eligible index hedge, entered as one row per index with its full
notional `N_ind` and notional-weighted residual maturity `M_ind`:

```text
RW(index)    = 0.7 × Σ_constituents [ weight × RW(constituent) ]
IH           = Σ_index [ RW(index) × M_ind × N_ind × DF(M_ind) ]
```

Article 384(2) gives two cases on page 614: all constituents in one sector and
credit quality (that risk weight times 0.7), or a weighted average of the
constituents' risk weights times 0.7. The prototype always computes the
weighted average, which reduces to the first case when every constituent has
the same risk weight. `IH` is a portfolio quantity: it is not allocated to
counterparties.

### 🧩 Portfolio aggregation

With `ρ = 0.5`, `DS = 0.65` and `β = 0.25`, summing over all counterparties:

```text
K_unhedged   = DS × sqrt[ (ρ × Σ_c SCVA(c))² + (1 − ρ²) × Σ_c SCVA(c)² ]

K_hedged     = sqrt[ (ρ × Σ_c (SCVA(c) − SNH(c)) − IH)²
                     + (1 − ρ²) × Σ_c (SCVA(c) − SNH(c))²
                     + Σ_c HMA(c) ]

No hedge rows:          BA-CVA = K_unhedged                                   Article 384(1)(b), (3)
One or more hedge rows: BA-CVA = β × K_unhedged + DS × (1 − β) × K_hedged      Article 384(1)(a), (2)
```

`K_unhedged` already includes `DS`, so `DS` is not applied to it a second
time in the full formula. `K_hedged` is reported **before** `DS`; the workbook
labels it "Hedged component before DS". The first term of each root is the
systematic component (counterparties correlated at `ρ`), the second the
idiosyncratic one.

The prototype rounds no intermediate value. A residual `SCVA(c) − SNH(c)`
that is negative, because a counterparty is overhedged, is kept as it is
inside the formula and not floored at zero (test T10 exercises it). The
capital is in units of the reporting currency.

---

## 🔢 Supervisory parameters

The constants are fixed in the VBA engine (`CORE_BACVA`) as private
constants; the Params sheet only displays them, with the locator the
prototype records. Page references are to the registered consolidated text.

| Symbol | Value | Meaning | Params cell | Params reference | Where the engine uses it |
| --- | --- | --- | --- | --- | --- |
| `α` | 1.4 | Exposure scaling factor; `SCVA` divides by it | `Alpha`, E10 | Art.384(2), p.612 | Netting-set contribution |
| `ρ` | 0.5 | Correlation between counterparties' credit spreads | `Rho`, E11 | Art.384(2), p.612 | Both roots |
| `DS` | 0.65 | CVA discount scalar (`DS_CVA`) | `DS`, E12 | Art.384(2)-(3), pp.611,615 | `K_unhedged`; the hedged term |
| `β` | 0.25 | Weight of the unhedged requirement in the full formula; Params calls it "Unhedged capital floor weight" | `Beta`, E13 | Art.384(2), p.611 | Full formula |
| — | 0.7 | Index risk-weight multiplier | `IndexFactor`, E14 | Art.384(2), p.614 | `RW(index)` |
| — | 0.05 | Rate in the supervisory discount factor | — | Art.384(2), p.613 (code comment) | `DF(M)` |
| `r_hc` | 1, 0.8, 0.5 | Table 2 correlations | — | Art.384 Table 2 | `SNH`, `HMA` |
| `RW` | 0.5 % to 12 % | Table 1 risk weights | Params rows 19 to 27 | Art.384 Table 1, p.614 (code comment) | Every `RW` |

The registered text prints `DS_CVA = 0,65` and `β = 0,25` on page 611 and
`α = 1,4` and `ρ = 0,5` on page 612. Changing a value on Params does not change
the calculation: the template's Params sheet says that regulatory constants are
fixed in the engine and the displayed values are reference information.

---

## 🗺️ The calculation on one page

```text
Inputs (caller)                    Engine (CORE_BACVA.Calculate)                   Outputs
---------------                    -----------------------------                   -------
Counterparties: sector, quality ─► RW(c) from Table 1
NettingSets: EAD, M, IMM, scope ─► DF per netting set ─► contribution RW×M×EAD×DF/1.4 ─► NettingSetCalc
                                   SCVA(c) = Σ contributions                         ─► CounterpartyCalc
SingleNameHedges: ref. sector,  ─► RW_h, r_hc, DF(M_h), H(h)
  quality, M, N, relationship      SNH(c) = Σ r×H,  HMA(c) = Σ (1−r²)×H²             ─► HedgeCalc, CounterpartyCalc
IndexHedges + IndexConstituents ─► RW(index) = 0.7 × Σ w×RW,  IH = Σ RW×M×N×DF      ─► IndexCalc
                                   K_unhedged (with DS), K_hedged (before DS)
                                   BA-CVA = K_unhedged                if no hedge row
                                          = β×K_unhedged + DS×(1−β)×K_hedged  otherwise ─► Results
```

Every input table is validated before any figure is written; a single invalid
row fails the whole run, with no partial result
([Outputs and Checks](Outputs-and-Checks), [Inputs](Inputs)). The sample
portfolio of the template gives **EUR 553,046.965386535**
([Worked Example](Worked-Example)).

---

## 🏷️ What K-CVA does and does not do

| Area | The prototype | Who decides |
| --- | --- | --- |
| Approach | Full BA-CVA, with the reduced formula when no hedge row is entered | Decision M2 |
| Exposure value | Taken as supplied per netting set, including collateral; not computed, no SA-CCR or IMM | Caller (M5) |
| Effective maturity | Taken as supplied in years; Article 162 and the cap at the longest contractual remaining maturity are not applied | Caller (M5) |
| Scope | Every netting set must be confirmed in scope (`InScope = Y`); Article 382 exclusions are not applied | Caller (M4) |
| Hedge eligibility | Every hedge must be confirmed eligible (`Eligible = Y`); Article 386 is not tested | Caller (M6) |
| Counterparty classification | Sector and credit quality are entered as codes; no rating is mapped, internal or external | Caller (M4) |
| Discount factor under IMM | `IMM = Y` sets `DF = 1` for that netting set | Caller attests the method |
| Currency | One reporting currency; no FX conversion; amounts unscaled | Caller attests on Params (M7) |
| Index positions | One pre-aggregated row per index (full notional, notional-weighted maturity) | Caller |
| Hedge direction | Positive protection-bought notionals only | Prototype choice |
| Errors | All-or-nothing: the first invalid input fails the run | Prototype choice (M7 open) |
| SA-CVA, simplified approach, combinations of approaches | Not implemented | M2; later work |
| Economic or accounting CVA | Out of scope | Decision A1 |

The prototype's own methodology lists these choices for previously open
decisions (one reporting currency, supplied EAD and maturity, explicit caller
attestations, positive protection-bought hedge notionals, one pre-aggregated
index row, all-or-nothing failure, strict typed input, no automatic rating
mapping) and states that they apply to the standalone prototype only and
close none of the repository's methodology decisions.

---

## ✅ What has been validated

Nothing, numerically or regulatorily.

| Evidence | What it shows | What it does not show |
| --- | --- | --- |
| The 22 TestCatalogue cases (T01–T22) | The VBA engine reproduces values computed by the prototype's own Decimal reference script, and rejects 12 invalid inputs | That the formulas match Article 384: the reference applies the same reading of the formulas, from the same source; its values are project-derived, `illustrative` under the [reference classes](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md#reference-classes) |
| Excel builds and synchronisation runs (#181, #182, the v0.2.0 closeout) | The workbook builds from source, compiles, and its checks pass on the maintainer's host | Any calculation: the PORTING record says none of these runs validates a calculation |
| Repository gates | File structure, formats and static rules | They read files only and never run a CVA calculation |

Under the methodology's completeness policy a rule counts as validated only
when a `published` or `independent` case passes for it; no such case exists,
and no rule is in the traceability table yet. See
[Validation Approach](Validation-Approach) and
[Test Catalogue](Test-Catalogue).

---

## 🧭 Where to go next

| To… | Read |
| --- | --- |
| See which articles and versions apply, and the open decisions | [Regulatory Basis](Regulatory-Basis) |
| Check the registered copy of the CRR and its hash | [Regulatory Sources](Regulatory-Sources) |
| Look up a risk weight, a correlation or the index treatment | [Risk Weights and Hedges](Risk-Weights-and-Hedges) |
| Follow the sample portfolio through every step | [Worked Example](Worked-Example) |
| Enter a portfolio | [Inputs](Inputs) |
| Read the result sheets | [Outputs and Checks](Outputs-and-Checks) |
| Call the engine from a formula or a macro | [Worksheet Functions](Worksheet-Functions) |

---

## 🔗 Related

- [Regulatory Basis](Regulatory-Basis) — the controlling text, approaches and decisions
- [Risk Weights and Hedges](Risk-Weights-and-Hedges) — Table 1, Table 2 and the index rule
- [Worked Example](Worked-Example) — the sample portfolio step by step
- [How It Works](How-It-Works) — the modules and the calculation flow
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
