# 🧮 Worked Example

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Sample](https://img.shields.io/badge/Sample-EUR_553%2C046.965386535-0969da?style=flat-square)](#-the-sample-portfolio)
[![Cases](https://img.shields.io/badge/Numeric_cases-T01--T10-0969da?style=flat-square)](#-the-ten-numeric-cases)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** The prototype's [docs/methodology/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md), [`tests/expected/prototype/expected.json`](https://github.com/danielep71/K-CVA/blob/main/tests/expected/prototype/expected.json) and [`tests/modules/TEST_Prototype.bas`](https://github.com/danielep71/K-CVA/blob/main/tests/modules/TEST_Prototype.bas) govern; where this page differs, the repository wins.

This page follows the template's sample portfolio through every step of the
prototype's BA-CVA calculation, from the inputs to the own funds requirement
of **EUR 553,046.965386535**, and then shows how the ten numeric cases of the
TestCatalogue (T01–T10) vary that portfolio. The formulas are explained on
[BA-CVA Overview](BA-CVA-Overview); the risk weights and correlations on
[Risk Weights and Hedges](Risk-Weights-and-Hedges).

**Status on 2026-12-26:** no version, tag or workbook of K-CVA has been
released. Milestone [v0.2.0 — Prototype setup](https://github.com/danielep71/K-CVA/milestone/2)
closed on 2026-12-26; the prototype is **unvalidated**. The figures on this
page are the prototype's: they show what its formulas give, and the
recalculation below agrees with them, but neither the formulas nor the
figures are validated. No registered source prints a BA-CVA example, so
every value here is `illustrative` under the
[reference classes](Regulatory-Sources#-reference-classes). The open milestone
is [v0.3.0 — Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3).

---

## 📏 Units and conventions

| Item | Convention |
| --- | --- |
| Currency | EUR, the template's reporting currency on Params; all amounts unscaled |
| Maturities | Years |
| Weights, risk weights, correlations | Decimals |
| Arithmetic | IEEE double in the engine; no intermediate rounding |
| Displayed figures | Rounded on this page for reading; the engine and the tests keep full precision |
| Tolerance | 0.000001 currency units, absolute, in the TestCatalogue |
| Calculation date | 2026-11-08 on Params; the engine takes no date, the adapter only checks the window 2025-01-01 to 2026-12-31 |

Constants: `α = 1.4`, `ρ = 0.5`, `DS = 0.65`, `β = 0.25`, index multiplier
`0.7`, discount rate `0.05`.

---

## 📋 The sample portfolio

The synthetic portfolio in the template (`src/workbook/CVA_Template.xlsx`) and
in [START-HERE.txt](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/START-HERE.txt):
two counterparties, two netting sets, a related-name hedge and a
mixed-constituent index hedge.

**Counterparties**

| CounterpartyID | Name | Sector | Credit quality | RW |
| --- | --- | --- | --- | --- |
| BANK | Bank A | FIN | CQS1_3 | 5.0 % |
| TECH | Technology B | TECH | CQS1_3 | 2.0 % |

**NettingSets**

| NettingSetID | CounterpartyID | EAD | Maturity (years) | IMM | In scope |
| --- | --- | --- | --- | --- | --- |
| NS1 | BANK | 10,000,000 | 3 | N | Y |
| NS2 | TECH | 5,000,000 | 2 | Y | Y |

**SingleNameHedges**

| HedgeID | CounterpartyID | Reference sector | Reference quality | Maturity | Notional | Relationship | Eligible |
| --- | --- | --- | --- | --- | --- | --- | --- |
| H1 | BANK | FIN | CQS1_3 | 3 | 2,000,000 | RELATED | Y |

**IndexHedges** and **IndexConstituents**

| IndexID | Weighted maturity | Full notional | Eligible |
| --- | --- | --- | --- |
| IDX1 | 4 | 1,000,000 | Y |

| IndexID | ConstituentID | Sector | Credit quality | Weight |
| --- | --- | --- | --- | --- |
| IDX1 | NAME1 | FIN | CQS1_3 | 0.6 |
| IDX1 | NAME2 | TECH | CQS1_3 | 0.4 |

Because there is at least one hedge row, the full BA-CVA formula applies,
Article 384(1)(a) and (2).

---

## 1️⃣ Step 1: discount factors

`DF(M) = (1 − exp(−0.05 × M)) / (0.05 × M)`, except that an `IMM = Y` netting
set takes `DF = 1`.

| Item | M | `0.05 × M` | DF |
| --- | --- | --- | --- |
| NS1 (IMM = N) | 3 | 0.15 | 0.9286134904996145 |
| NS2 (IMM = Y) | 2 | — | **1** (the formula would give 0.9516258196404048) |
| H1 | 3 | 0.15 | 0.9286134904996145 |
| IDX1 | 4 | 0.20 | 0.9063462346100909 |

---

## 2️⃣ Step 2: SCVA per counterparty

Each netting set contributes `RW × M × EAD × DF / α`; a counterparty's `SCVA`
is the sum of its netting sets' contributions (here one each).

| Netting set | RW × M × EAD | × DF | ÷ 1.4 = SCVA contribution |
| --- | --- | --- | --- |
| NS1 (BANK) | 0.05 × 3 × 10,000,000 = 1,500,000 | 1,392,920.2357494219 | **994,943.0255353014** |
| NS2 (TECH) | 0.02 × 2 × 5,000,000 = 200,000 | 200,000 | **142,857.1428571429** |

```text
Σ SCVA   = 1,137,800.1683924443
Σ SCVA²  = 1,010,319,787,326.6456
```

---

## 3️⃣ Step 3: the single-name hedge

H1 hedges BANK through a legally related reference name: `r_hc = 0.8`
(Article 386(3)(a)(ii)).

```text
H(H1)     = RW_h × M_h × N_h × DF_h = 0.05 × 3 × 2,000,000 × 0.9286134904996145
          = 278,584.0471498844
SNH(BANK) = 0.8 × 278,584.0471498844                 = 222,867.2377199075
HMA(BANK) = (1 − 0.8²) × 278,584.0471498844²          = 27,939,265,677.5072   (currency squared)
```

TECH has no single-name hedge: `SNH(TECH) = 0`, `HMA(TECH) = 0`.

---

## 4️⃣ Step 4: the index hedge

```text
RW(IDX1) = 0.7 × (0.6 × 0.05 + 0.4 × 0.02) = 0.7 × 0.038 = 0.0266
IH       = 0.0266 × 4 × 1,000,000 × 0.9063462346100909
         = 106,400 × 0.9063462346100909
         = 96,435.23936251368
```

---

## 5️⃣ Step 5: residuals

The residual of each counterparty is `SCVA(c) − SNH(c)`.

| Counterparty | SCVA | SNH | Residual | HMA |
| --- | --- | --- | --- | --- |
| BANK | 994,943.0255353014 | 222,867.2377199075 | 772,075.7878153939 | 27,939,265,677.5072 |
| TECH | 142,857.1428571429 | 0 | 142,857.1428571429 | 0 |

```text
Σ residual   = 914,932.9306725367
Σ residual²  = 616,509,185,396.0673
Σ HMA        = 27,939,265,677.5072
```

These are the figures CounterpartyCalc shows (columns RW, SCVA, SNH, HMA and
Residual).

---

## 6️⃣ Step 6: the unhedged requirement

```text
K_unhedged = DS × sqrt[ (ρ × Σ SCVA)² + (1 − ρ²) × Σ SCVA² ]
           = 0.65 × sqrt[ 568,900.0841962221² + 0.75 × 1,010,319,787,326.6456 ]
           = 0.65 × sqrt[ 323,647,305,798.4686 + 757,739,840,494.9843 ]
           = 0.65 × sqrt[ 1,081,387,146,293.4529 ]
           = 0.65 × 1,039,897.6614520551
           = 675,933.4799438359
```

This is Results' "Unhedged BA-CVA" and, on its own, the requirement the
portfolio would have without any hedge row (test T02).

---

## 7️⃣ Step 7: the hedged component

```text
K_hedged = sqrt[ (ρ × Σ residual − IH)² + (1 − ρ²) × Σ residual² + Σ HMA ]
         = sqrt[ (457,466.4653362684 − 96,435.2393625137)²
                 + 0.75 × 616,509,185,396.0673
                 + 27,939,265,677.5072 ]
         = sqrt[ 361,031.2259737547²  + 462,381,889,047.0504 + 27,939,265,677.5072 ]
         = sqrt[ 130,343,546,128.1123 + 462,381,889,047.0504 + 27,939,265,677.5072 ]
         = sqrt[ 620,664,700,852.6699 ]
         = 787,822.7597960533
```

This is Results' "Hedged component before DS"; `DS` is applied in the next
step, not here.

---

## 8️⃣ Step 8: the own funds requirement

```text
BA-CVA = β × K_unhedged + DS × (1 − β) × K_hedged
       = 0.25 × 675,933.4799438359 + 0.65 × 0.75 × 787,822.7597960533
       = 168,983.3699859590 + 384,063.5954005760
       = 553,046.965386535
```

**EUR 553,046.965386535**, which is Results' "BA-CVA own funds requirement",
the value START-HERE.txt and the validation notes give for the sample, and the
expected value of test T07. The hedges lower the requirement by
122,886.5145573008 against the unhedged 675,933.4799438359: the β-weighted
unhedged term keeps a quarter of the unhedged requirement whatever the
hedges, and the hedged term carries the rest.

### 📤 Where the figures appear in the workbook

| Figure | Sheet | Value |
| --- | --- | --- |
| SCVA contributions, DF, RW per netting set | NettingSetCalc | 994,943.03 and 142,857.14 |
| RW, SCVA, SNH, HMA, residual per counterparty | CounterpartyCalc | See step 5 |
| RW, correlation, DF, SNH and HMA contributions per hedge | HedgeCalc | 5.00 %, 80.00 %, 0.928613, 222,867.24, 27,939,265,677.51 |
| RW (with 0.7), DF, IH contribution per index | IndexCalc | 2.66 %, 0.906346, 96,435.24 |
| Unhedged BA-CVA | Results E7 | 675,933.48 |
| Hedged component before DS | Results E8 | 787,822.76 |
| Index hedge offset IH | Results E9 | 96,435.24 |
| BA-CVA own funds requirement | Results E10 | 553,046.97 |

Displayed values follow the workbook's number formats; the cells hold full
precision ([Outputs and Checks](Outputs-and-Checks)).

---

## 🔟 The ten numeric cases

TestCatalogue's numeric cases T01–T10 (rows 7 to 16 of the sheet) start from
the same counterparties, netting sets and hedges and change one thing at a
time. `TEST_Prototype.RunPrototypeTests` builds each input set in memory,
calls `CVA_Functions.CVA_Calculate`, and compares the returned requirement
with the expected value within 0.000001; the user's portfolio on the input
sheets is not touched.

| Case | Description (TestCatalogue) | What the case uses | Formula | Expected |
| --- | --- | --- | --- | --- |
| T01 | Single counterparty | BANK and NS1 only; no hedge | Reduced | 646,712.9665979459 |
| T02 | Two counterparties / IMM | BANK/NS1 and TECH/NS2 (IMM, DF = 1); no hedge | Reduced | 675,933.4799438358 |
| T03 | Direct single-name hedge | T02 plus H1 with relationship DIRECT | Full | 541,768.4863844134 |
| T04 | Related-name hedge | H1 RELATED | Full | 576,737.626095336 |
| T05 | Sector hedge | H1 SECTOR | Full | 624,181.9188917796 |
| T06 | Mixed index constituents | T02 plus IDX1 (FIN 0.6, TECH 0.4); no single-name hedge | Full | 651,820.7723243651 |
| T07 | Single-name and index hedges | H1 RELATED and IDX1: the sample portfolio | Full | 553,046.9653865349 |
| T08 | Two netting sets, one counterparty | T02 plus NS3, a copy of NS1 for BANK (BANK has two netting sets) | Reduced | 1,319,706.4112787386 |
| T09 | Zero EAD | T01 with EAD 0 | Reduced | 0 |
| T10 | Overhedge remains in variance | T02 plus H1 DIRECT with notional 20,000,000 | Full | 1,027,288.0835771651 |

The expected values are those of
[`expected.json`](https://github.com/danielep71/K-CVA/blob/main/tests/expected/prototype/expected.json)
and of the TestCatalogue sheet; the VBA module types the same values rounded to at
most 15 significant digits (for example 553046.965386535). The rest of the catalogue,
T11–T22, are invalid inputs the engine must reject
([Test Catalogue](Test-Catalogue)).

### ✏️ Reproducing three of them

**T01, one counterparty.** With a single counterparty the two terms under the
root collapse: `(ρ × S)² + (1 − ρ²) × S² = S²`, so `K_unhedged = DS × SCVA`.

```text
T01 = 0.65 × 994,943.0255353014 = 646,712.9665979459
```

**T02, two counterparties.** Step 6 above, without the hedges:

```text
T02 = 0.65 × sqrt[ (0.5 × 1,137,800.1683924443)² + 0.75 × 1,010,319,787,326.6456 ]
    = 675,933.4799438359
```

The engine's double gives …359 where the 50-digit reference gives …358; the
difference, about 1.2E-10, is far inside the tolerance.

**T03, a direct hedge.** `r_hc = 1`: SNH takes the whole of `H(H1)` and HMA
is zero; there is no index.

```text
residual(BANK) = 994,943.0255353014 − 278,584.0471498844 = 716,358.9783854170
K_hedged       = sqrt[ (0.5 × (716,358.9783854170 + 142,857.1428571429))²
                       + 0.75 × (716,358.9783854170² + 142,857.1428571429²) ]
               = 764,687.4182532401
T03            = 0.25 × 675,933.4799438359 + 0.4875 × 764,687.4182532401
               = 541,768.4863844136
```

### 🔍 What the cases show between them

| Comparison | Effect |
| --- | --- |
| T03 → T04 → T05 | Weaker relationship (correlation 1 → 0.8 → 0.5): less offset, more HMA, higher requirement (541,768 → 576,737 → 624,182) |
| T02 → T06 | An index hedge alone lowers 675,933 to 651,821 |
| T04 and T06 → T07 | Both hedges together give the lowest hedged figure, 553,047 |
| T02 → T08 | A second netting set of BANK doubles its SCVA; the requirement almost doubles (1,319,706) |
| T09 | A zero exposure gives exactly zero |
| T10 | A direct hedge ten times H1's notional makes BANK's residual strongly negative; it is kept, and the requirement rises to 1,027,288 |

The validation notes add two manual checks on the built workbook: clearing
both hedge tables and all constituents must give the unhedged 675,933.479943836
(T02), and doubling every EAD and every hedge notional must double the
requirement ([validation notes](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/VALIDATION.md)).
They have not been recorded yet.

---

## 🐍 The reference script

[`tests/derivations/prototype_reference.py`](https://github.com/danielep71/K-CVA/blob/main/tests/derivations/prototype_reference.py)
computed the ten expected values and wrote `expected.json`. It differs from
the engine in arithmetic, not in method:

| Point | Engine (`CORE_BACVA`) | Reference script |
| --- | --- | --- |
| Arithmetic | VBA `Double` | Python `Decimal`, 50 significant digits |
| Discount factor | Exponential, with a series for `0.05 × M` below 1E-05 | Exponential |
| Aggregation | `(ρ × Σx)² + (1 − ρ²) × Σx²`, the systematic/idiosyncratic form | `Σx² + 2ρ² × Σ_(i<j) x_i x_j`, pairwise covariance |
| Hedged term | `(ρ × Σd − IH)² + (1 − ρ²) × Σd² + ΣHMA` | `Σd² + 2ρ² Σ_(i<j) d_i d_j − 2ρ × Σd × IH + IH² + basis` |
| Inputs | Validated tables | Amounts written into the script |

The two aggregation forms are algebraically identical, so the agreement
checks the VBA coding and its floating-point behaviour, not the reading of
Article 384: both implement the same transcription, from the same author.
The cases are synthetic analytical checks, not third-party or published
benchmark values; the porting record keeps the script's independence
"not certified by porting", and the fixtures and expected values are
labelled unvalidated
([PORTING.md](https://github.com/danielep71/K-CVA/blob/main/docs/prototype/PORTING.md)).
They are `illustrative` under the methodology's reference classes and
validate no rule.

---

## 🔗 Related

- [BA-CVA Overview](BA-CVA-Overview) — the formulas behind each step
- [Risk Weights and Hedges](Risk-Weights-and-Hedges) — Table 1, Table 2 and the index rule
- [Test Catalogue](Test-Catalogue) — all 22 cases, the invalid inputs included
- [Outputs and Checks](Outputs-and-Checks) — where each figure appears
- [Validation Approach](Validation-Approach) · [Home](Home)
