# 🧾 Worksheet Functions

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![API](https://img.shields.io/badge/Public_API-3_functions-217346?style=flat-square)](#-the-supported-api)
[![FormulaTest](https://img.shields.io/badge/FormulaTest-planned_%23276-0969da?style=flat-square)](https://github.com/danielep71/K-CVA/issues/276)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/PUBLIC_API.txt](https://github.com/danielep71/K-CVA/blob/main/docs/PUBLIC_API.txt) and [docs/contracts/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) govern; where this page differs, the repository wins.

The prototype's public facade, `CVA_Functions`, has three functions: one that
calculates a whole portfolio from arrays, and two building blocks of
Article 384 that can also be typed into a cell. This page gives their exact
declarations, their arguments and results, how to call them from VBA and from
a worksheet, and how they report an error.

**Status on 2026-12-26:** no version, tag or workbook has been released;
v0.2.0 closed on 2026-12-26. The three functions are the prototype's facade,
inventoried for porting only, with **no numerical acceptance** (#180). A
FormulaTest sheet that tests the two worksheet functions against Excel's own
formulas is planned in v0.3.0
([#276](https://github.com/danielep71/K-CVA/issues/276)).

---

## 📚 The supported API

A VBA `Public` declaration is supported only if
[docs/PUBLIC_API.txt](https://github.com/danielep71/K-CVA/blob/main/docs/PUBLIC_API.txt)
inventories it, and the `vba-public-api` gate checks that the public
declarations of `src/modules/` match that file one to one, signatures
included. It lists:

| Function | Declaration |
| --- | --- |
| `CVA_Calculate` | `Public Function CVA_Calculate(ByVal CP As Variant, ByVal NS As Variant, ByVal SN As Variant, ByVal IX As Variant, ByVal IC As Variant) As Variant` |
| `CVA_Discount` | `Public Function CVA_Discount(ByVal Maturity As Double) As Double` |
| `CVA_RiskWeight` | `Public Function CVA_RiskWeight(ByVal Sector As String, ByVal Quality As String) As Double` |

Each is a one-line delegation to `CORE_BACVA` (`Calculate`, `Discount`,
`RiskWeight`): the facade holds no formula of its own, mutates no Excel state
and never turns an error into a value. `CORE_BACVA` itself is
`Option Private Module`, which keeps its procedures out of other VBA projects
and out of the macro list; `CVA_Functions` is the supported entry point.
`Option Private Module` limits visibility; it is not a security boundary.

---

## 🧮 `CVA_Calculate`

Calculates the BA-CVA of a portfolio and returns every intermediate value.

### Arguments

Five one-based, rectangular, two-dimensional `Variant` arrays, columns in this
order. `Empty` stands for an empty optional table (SN, IX, IC). No Excel
object is passed to the core.

| Argument | Table | Columns |
| --- | --- | --- |
| `CP` | Counterparties | CounterpartyID, Name, Sector, Quality |
| `NS` | Netting sets | NettingSetID, CounterpartyID, EAD, MaturityYears, IMM, InScope |
| `SN` | Single-name hedges | HedgeID, CounterpartyID, ReferenceSector, ReferenceQuality, MaturityYears, Notional, Relationship, Eligible |
| `IX` | Index hedges | IndexID, WeightedMaturityYears, FullNotional, Eligible |
| `IC` | Index constituents | IndexID, ConstituentID, Sector, Quality, Weight |

The rules are those of the workbook's input sheets
([Inputs](Inputs#-rules-common-to-every-table)): text IDs, trimmed, unique
and matched case-insensitively with `StrComp` in text mode; exact uppercase
codes; typed numbers only; EAD ≥ 0, every other amount, maturity and weight
> 0; `IMM` `Y` or `N`; `InScope` and `Eligible` `Y`; weights ≤ 1 and summing
to 1 per index within 1E-10; every counterparty with a netting set; every
foreign key resolved. CP and NS must have at least one row.

The function does not read Params: the calculation date and the reporting
currency are checked by the workbook's adapter, not by the facade. A caller
using `CVA_Calculate` directly is responsible for the date window and for
supplying amounts in one currency.

### Result

A **zero-based** `Variant` array of eight elements:

| Index | Element | Shape |
| --- | --- | --- |
| 0 | Counterparty detail | One-based `(1 To NC, 1 To 7)` |
| 1 | Netting-set detail | One-based `(1 To NN, 1 To 7)` |
| 2 | Single-name hedge detail | One-based `(1 To NH, 1 To 7)`, or `Empty` without single-name hedges |
| 3 | Index hedge detail | One-based `(1 To NI, 1 To 6)`, or `Empty` without index hedges |
| 4 | `U`, unhedged BA-CVA | `Double` |
| 5 | `H`, hedged component before DS | `Double` |
| 6 | Capital: the BA-CVA own funds requirement | `Double` |
| 7 | `IH`, index hedge offset | `Double` |

Detail columns match the workbook's output headers
([Outputs and Checks](Outputs-and-Checks#-the-calculation-sheets)):

| Element | Columns |
| --- | --- |
| 0 | CounterpartyID, Name, RW, SCVA, SNH, HMA, Residual |
| 1 | NettingSetID, CounterpartyID, EAD, Maturity, DF, RW, SCVA contribution |
| 2 | HedgeID, CounterpartyID, RW, Correlation, DF, SNH contribution, HMA contribution |
| 3 | IndexID, Maturity, Notional, RW (with the 0.7 factor), DF, IH contribution |

Element 6 equals element 4 when SN and IX are both empty; otherwise it is
0.25 × U + 0.65 × 0.75 × H. Rows keep the input order.

### Calling it from VBA

```vb
Dim CP(1 To 1, 1 To 4) As Variant, NS(1 To 1, 1 To 6) As Variant
Dim R As Variant
CP(1, 1) = "BANK": CP(1, 2) = "Bank A": CP(1, 3) = "FIN": CP(1, 4) = "CQS1_3"
NS(1, 1) = "NS1": NS(1, 2) = "BANK": NS(1, 3) = 10000000#: NS(1, 4) = 3#
NS(1, 5) = "N": NS(1, 6) = "Y"
R = CVA_Functions.CVA_Calculate(CP, NS, Empty, Empty, Empty)
Debug.Print R(6)   ' 646712.966597946, TestCatalogue case T01
```

Numbers must be typed: `10000000#` is a `Double`, while `"10000000"` would be
rejected as text. To pass a worksheet range, pass its values
(`Range(...).Value2`, which gives a one-based 2-D array for a range of two or
more cells), not the `Range` object, and leave out wholly blank rows as
`M_Main.ReadTable` does: the core validates every row it receives.

`CVA_Calculate` is meant to be called from VBA. Its result is an array of
arrays, which a worksheet cell cannot display, so it is not a worksheet
function in practice.

---

## 📉 `CVA_Discount`

```vb
Public Function CVA_Discount(ByVal Maturity As Double) As Double
```

The supervisory discount factor of Article 384(2) for a maturity in years:

DF(M) = (1 − e^(−0.05·M)) / (0.05·M)

computed with the series 1 − x/2 + x²/6 − x³/24 (x = 0.05·M) when x < 1E-05,
to avoid cancellation near zero. `Maturity` must be positive; zero or a
negative value raises `Maturity must be positive.` (`vbObjectError + 2048`).
The function does not apply the IMM rule (DF = 1 for a netting set under
Title II, Chapter 6, Section 6): that choice is made by `CVA_Calculate` from
the IMM flag.

| Formula in a cell | Result |
| --- | --- |
| `=CVA_Discount(1)` | 0.9754115099857197 |
| `=CVA_Discount(3)` | 0.9286134904996145 |
| `=CVA_Discount(4)` | 0.9063462346100909 |
| `=CVA_Discount(0.0001)` | 0.9999975000041667 (series branch) |
| `=CVA_Discount(0)` | an error (see [below](#errors-in-a-cell)) |

Values are shown to 16 significant digits; Excel displays at most 15.

---

## 🏷️ `CVA_RiskWeight`

```vb
Public Function CVA_RiskWeight(ByVal Sector As String, ByVal Quality As String) As Double
```

The Table 1 risk weight of Article 384 for a sector and credit-quality code,
as a decimal. Codes are uppercase and exact; the quality is checked first.

| Sector | `CQS1_3` | `CQS4_6` or `UNRATED` |
| --- | --- | --- |
| `SOV` | 0.005 | 0.02 |
| `PSE` | 0.01 | 0.04 |
| `FIN` | 0.05 | 0.12 |
| `IND` | 0.03 | 0.07 |
| `CONS` | 0.03 | 0.085 |
| `TECH` | 0.02 | 0.055 |
| `HEALTH` | 0.015 | 0.05 |
| `OTHER` | 0.05 | 0.12 |

Another quality raises `Invalid credit quality.`; another sector
`Invalid sector code.` Unlike `CVA_Calculate`, this function does not trim
its arguments: `" FIN"` is an unknown sector.

| Formula in a cell | Result |
| --- | --- |
| `=CVA_RiskWeight("FIN","CQS1_3")` | 0.05 |
| `=CVA_RiskWeight("CONS","UNRATED")` | 0.085 |
| `=CVA_RiskWeight("fin","CQS1_3")` | an error: codes are case-sensitive |

The sector descriptions behind the codes are on Params and on
[Risk Weights and Hedges](Risk-Weights-and-Hedges).

---

## 🧷 Using the functions in a worksheet

In a workbook built from source, `CVA_Functions` is an ordinary standard
module, so `CVA_Discount` and `CVA_RiskWeight` can be typed into any cell of
that workbook and appear among the user-defined functions of **Insert
Function**. From another open workbook, qualify the name with the workbook's
(`='K-CVA_Prototype-<sha7>.xlsm'!CVA_Discount(3)`). Neither function changes
Excel state or shows a dialog, and both are non-volatile: they recalculate
when their arguments change.

Macros must be enabled for the functions to calculate. The template
`CVA_Template.xlsx` contains no VBA, so the functions exist only in a built
workbook.

### Errors in a cell

The functions raise a VBA error on invalid input rather than return a
documented error value. When a user-defined function raises an unhandled
error, Excel shows **`#VALUE!`** in the cell; the message text is not shown.
The house style allows worksheet functions to return a documented `CVErr`
value instead; the prototype does not do so. To see the message, call the
function from the Immediate window, for example `? CVA_Discount(0)`, which
stops with the error's description. This behaviour has not been recorded in
an Excel run of the repository.

---

## 🧪 FormulaTest (planned)

Issue [#276](https://github.com/danielep71/K-CVA/issues/276) adds a
**FormulaTest** sheet next to TestCatalogue. Its acceptance criteria call for:

- `CVA_Discount` against `(1-EXP(-0.05*M))/(0.05*M)`, including a maturity on
  the series branch and an invalid maturity that must show the error;
- `CVA_RiskWeight` for every sector and credit-quality pair, against the
  values of Table 1 on Params, and an unknown code;
- a relative-difference tolerance, a Rule column citing Article 384, and the
  results counted by the build beside the 22 TestCatalogue cases.

Until then, the two functions are exercised only through `CVA_Calculate` by
the 22 cases of [Test Catalogue](Test-Catalogue).

---

## 🔗 Related

- [How It Works](How-It-Works) — the core behind the facade
- [Outputs and Checks](Outputs-and-Checks) — the detail columns on the sheets
- [Inputs](Inputs) — the rules `CVA_Calculate` applies
- [BA-CVA Overview](BA-CVA-Overview) — the formulas of Article 384
- [Test Catalogue](Test-Catalogue) · [Home](Home)
