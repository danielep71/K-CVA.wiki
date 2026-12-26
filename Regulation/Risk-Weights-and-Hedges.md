# 🛡️ Risk Weights and Hedges

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Tables](https://img.shields.io/badge/Article_384-Table_1_%C2%B7_Table_2-1f3a5f?style=flat-square)](#-table-1-risk-weights)
[![Hedges](https://img.shields.io/badge/Hedges-Article_386%283%29-0969da?style=flat-square)](#-eligible-hedges-under-article-386)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** The prototype's [docs/methodology/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md), its contract [docs/contracts/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) and [`src/core/CORE_BACVA.bas`](https://github.com/danielep71/K-CVA/blob/main/src/core/CORE_BACVA.bas) govern; where this page differs, the repository wins.

This page covers the supervisory risk weights of Article 384 Table 1, the
correlations of Table 2, the hedges Article 386(3) lets the BA-CVA recognise,
and how the prototype applies them to counterparties, single-name hedges and
index hedges. It also says what the caller must establish, because the
prototype classifies nothing and tests no eligibility itself. The formulas
these values enter are on [BA-CVA Overview](BA-CVA-Overview).

**Status on 2026-12-26:** no version, tag or workbook of K-CVA has been
released. Milestone [v0.2.0 — Prototype setup](https://github.com/danielep71/K-CVA/milestone/2)
closed on 2026-12-26; the prototype is **unvalidated**. The values below are
the prototype's transcription of Tables 1 and 2, coded in `CORE_BACVA` and
shown on Params; the repository methodology has not yet transcribed or checked
them (its traceability table is empty). This page compares them with the
text of the registered copy, page 614. The open milestone is
[v0.3.0 — Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3).

---

## 📊 Table 1: risk weights

Article 384(2) maps each counterparty, and the reference name of each
single-name hedge and each index constituent, to a risk weight from a
combination of **sector** and **credit quality** (Table 1, printed page 614).
The prototype encodes the sector as one of eight codes and the credit quality
as one of three buckets.

| Code | Table 1 sector (registered text, page 614) | Params description (rows 20 to 27) | CQS1_3 | CQS4_6 or UNRATED |
| --- | --- | --- | --- | --- |
| `SOV` | Central government, including central banks, multilateral development banks and international organisations referred to in Article 117(2) or Article 118 | Central governments, central banks, qualifying MDBs / IOs | 0.5 % | 2.0 % |
| `PSE` | Regional government or local authority and public sector entities | Regional / local governments and public sector entities | 1.0 % | 4.0 % |
| `FIN` | Financial sector entities, including credit institutions incorporated or established by a central government, a regional government or a local authority, and promotional lenders | Financial sector entities, including promotional lenders | 5.0 % | 12.0 % |
| `IND` | Basic materials, energy, industrials, agriculture, manufacturing, mining and quarrying | Basic materials, energy, industrials, agriculture, manufacturing, mining | 3.0 % | 7.0 % |
| `CONS` | Consumer goods and services, transportation and storage, administrative and support service activities | Consumer goods/services, transport/storage, admin/support | 3.0 % | 8.5 % |
| `TECH` | Technology, telecommunications | Technology and telecommunications | 2.0 % | 5.5 % |
| `HEALTH` | Health care, utilities, professional and technical activities | Health care, utilities, professional and technical activities | 1.5 % | 5.0 % |
| `OTHER` | Other sector | Other sectors | 5.0 % | 12.0 % |

The sixteen values in `CORE_BACVA.RiskWeight` are the same as those printed in
the registered text: 0.005/0.02, 0.01/0.04, 0.05/0.12, 0.03/0.07, 0.03/0.085,
0.02/0.055, 0.015/0.05 and 0.05/0.12. `FIN` and `OTHER` share one branch of
the code because their weights are equal. The Params descriptions are
abbreviations; the sector's scope is the one in the CRR.

### 🏷️ Credit quality

| Code | Table 1 column | Comment |
| --- | --- | --- |
| `CQS1_3` | Credit quality step 1 to 3 | The lower weight |
| `CQS4_6` | Credit quality step 4 to 6 and not rated | Same weight as `UNRATED` |
| `UNRATED` | Credit quality step 4 to 6 and not rated | Kept as its own code so the input says why the higher weight applies |

Article 384(2) (page 612) adds that where there is no external rating, an
institution may, subject to approval by the competent authority, map the
internal rating to a corresponding external rating and use the column for
step 1 to 3 or step 4 to 6; otherwise the unrated weights apply. The
prototype does no mapping: the caller enters the bucket, and the
Counterparties sheet says "The caller owns classification and any approved
internal-rating mapping."

### ✔️ Validation of codes

- Sector and credit quality are **text**, upper case and exact; any other
  value is rejected ("Invalid sector code.", "Invalid credit quality.").
  Surrounding spaces are trimmed, but the case is not changed: `fin` is
  rejected.
- The workbook offers drop-down lists for both columns on Counterparties,
  SingleNameHedges and IndexConstituents.
- `CVA_RiskWeight(Sector, Quality)` returns the weight in a cell
  ([Worksheet Functions](Worksheet-Functions)).

---

## 🔗 Table 2: correlations

For each single-name hedge, Article 384(2) uses a supervisory correlation
`r_hc` between the credit spread of the counterparty and that of the hedge's
reference name, from Table 2 (page 614). The three rows of Table 2 refer to the
three cases of Article 386(3), point (a).

| Code | Article 386(3)(a) | Reference name of the CDS | `r_hc` |
| --- | --- | --- | --- |
| `DIRECT` | (i) | The counterparty directly | 100 % |
| `RELATED` | (ii) | An entity legally related to the counterparty: parent and subsidiary, or two subsidiaries of a common parent | 80 % |
| `SECTOR` | (iii) | An entity that belongs to the same sector and region as the counterparty | 50 % |

The prototype codes them as 1, 0.8 and 0.5; any other relationship is
rejected ("Invalid Article 386(3)(a) relationship."). It does not check that
the relationship is true: the caller establishes it.

---

## 🧾 Eligible hedges under Article 386

Article 386 (pages 615 and 616) sets which hedges count.

| Paragraph | Requirement |
| --- | --- |
| 386(1)(a) | Used for the purpose of mitigating CVA risk and managed as such |
| 386(1)(b) | Entered into with third parties, or with the institution's trading book as an internal hedge complying with Article 106(7) |
| 386(1)(c) | Only instruments of paragraphs 2 (SA-CVA) and 3 (BA-CVA) can be recognised |
| 386(3)(a) | For the BA-CVA: single-name credit default swaps and single-name contingent credit default swaps referencing the counterparty directly, a legally related entity, or an entity of the same sector and region |
| 386(3)(b) | For the BA-CVA: index credit default swaps |
| 386(4) and (5) | Recognised third-party hedges are not subject to market-risk own funds requirements (Title IV); hedges not recognised are |

The prototype requires `Eligible = Y` on every single-name and index hedge
row and rejects the run otherwise ("Hedge eligibility must be confirmed.",
"Index eligibility must be confirmed."). `Y` is an attestation by the caller,
not a test. The engine recognises only the two instrument types of
paragraph 3; it has no notion of other hedging instruments.

---

## 🛡️ Single-name hedges

Each row of SingleNameHedges is one eligible single-name hedge of one
counterparty.

| Column | Meaning | Rule |
| --- | --- | --- |
| HedgeID | Identifier | Text, unique (case-insensitive) |
| CounterpartyID | The counterparty hedged | Must exist on Counterparties |
| ReferenceSector, ReferenceQuality | Table 1 category of the CDS reference name | Valid codes; give `RW_h` |
| MaturityYears | Residual maturity `M_h` | Typed number, strictly positive |
| Notional | Notional `N_h`, reporting currency | Typed number, strictly positive: protection bought |
| Relationship | `DIRECT`, `RELATED` or `SECTOR` | Gives `r_hc` |
| Eligible | `Y` | Attestation |

For each hedge the engine computes the hedge's supervisory amount and its two
contributions:

```text
DF_h      = (1 − exp(−0.05 × M_h)) / (0.05 × M_h)
H(h)      = RW_h × M_h × N_h × DF_h
SNH(c)   += r_hc × H(h)                 offsets SCVA(c)
HMA(c)   += (1 − r_hc²) × H(h)²          added to the variance under the root
```

| Relationship | Share of `H(h)` that offsets `SCVA(c)` | Share of `H(h)²` added as HMA |
| --- | --- | --- |
| `DIRECT` | 100 % | 0 |
| `RELATED` | 80 % | 36 % |
| `SECTOR` | 50 % | 75 % |

A direct hedge offsets fully and adds nothing to HMA; a sector hedge offsets
half and leaves three quarters of its square as unhedgeable variance. Tests
T03, T04 and T05 run the same hedge with the three relationships
([Worked Example](Worked-Example#-the-ten-numeric-cases)). Single-name hedges
always use the exponential discount factor; the `IMM` flag applies to netting
sets only. HedgeCalc shows `RW`, correlation, `DF`, the SNH contribution and
the HMA contribution of each hedge.

---

## 📊 Index hedges

Article 384(2) recognises positions in an index CDS by their **full notional**
and, where there is more than one position in the same index, their
**notional-weighted maturity** (page 613). The prototype expects the caller to
do that aggregation: **one row per index** on IndexHedges.

| Table | Column | Rule |
| --- | --- | --- |
| IndexHedges | IndexID | Text, unique |
| | WeightedMaturityYears | Strictly positive; the notional-weighted residual maturity of all positions in the index |
| | FullNotional | Strictly positive |
| | Eligible | `Y` |
| IndexConstituents | IndexID | Must exist on IndexHedges |
| | ConstituentID | Text, unique within its index |
| | Sector, Quality | Table 1 codes of the constituent |
| | Weight | Positive decimal, at most 1 |

### ⚖️ The index risk weight

Page 614 gives two cases: if all constituents share one sector and credit
quality, the index risk weight is that Table 1 weight times 0.7; otherwise it
is the weighted average of the constituents' Table 1 weights times 0.7. The
prototype always computes the weighted average, which equals the first case
when every constituent has the same weight:

```text
RW(index) = 0.7 × Σ_constituents [ weight × RW(sector, quality) ]
DF_ind    = (1 − exp(−0.05 × M_ind)) / (0.05 × M_ind)
IH       += RW(index) × M_ind × N_ind × DF_ind
```

- **Weights must sum to 1** within 1E-10 for each index; they are never
  normalised silently ("Index constituent weights must sum to 1."). A weight
  above 1 is rejected.
- **Every constituent is validated** before any aggregation, including a row
  whose IndexID matches no index ("orphan" constituent, test T20) and a
  repeated (index, constituent) pair (test T21).
- **An index with no constituent** fails the weight check (its sum is 0).
- `IH` is a portfolio amount: it enters only the systematic term of
  `K_hedged`, as `(ρ × Σ(SCVA − SNH) − IH)²`, and is not allocated to any
  counterparty. IndexCalc shows `RW` (multiplier included), `DF` and each
  index's contribution; Results shows the total as "Index hedge offset IH".

In the sample index, constituents `FIN`/`CQS1_3` (5 %) at weight 0.6 and
`TECH`/`CQS1_3` (2 %) at weight 0.4 give `RW(index) = 0.7 × (0.03 + 0.008) =
0.0266` ([Worked Example](Worked-Example)).

---

## ➖ Overhedging

A counterparty's residual `SCVA(c) − SNH(c)` can be negative when its hedges
exceed its exposure term. The prototype keeps the negative residual inside
the formula: it is not floored at zero, so an overhedge raises the
idiosyncratic term `(1 − ρ²) × Σ residual²` and can lower the systematic one.
The CounterpartyCalc sheet says so ("negative residuals are retained"). Test
T10 hedges the sample's bank counterparty with a direct notional of 20,000,000
and expects 1,027,288.083577165, higher than the unhedged 675,933.479943836.

---

## 👤 What the caller must establish

| The caller establishes | Provision | The prototype's check |
| --- | --- | --- |
| The counterparty's sector and credit quality, with any approved internal-rating mapping | Article 384(2), Table 1 | Codes valid |
| That every hedge meets Article 386(1) and is of a type in Article 386(3) | Article 386 | `Eligible = Y` |
| The legal or sector relationship of each single-name hedge | Article 386(3)(a)(i)–(iii) | Code valid |
| The reference name's sector and credit quality | Table 1 | Codes valid |
| The aggregation of positions in the same index, by full notional and notional-weighted maturity | Article 384(2) | One row per index |
| The complete list of index constituents and their weights | Article 384(2) | Weights sum to 1 |
| That hedge notionals are protection bought, in the reporting currency | — | Strictly positive |

No automatic hedge-eligibility or transaction-scope decision is made. These
choices are the prototype's; the repository's decisions on hedges and
eligibility (M6) and classification (M4) remain open
([Regulatory Basis](Regulatory-Basis#-the-decision-register)).

---

## 🔗 Related

- [BA-CVA Overview](BA-CVA-Overview) — where `RW`, `SNH`, `HMA` and `IH` enter
- [Inputs](Inputs) — the hedge and constituent tables column by column
- [Worked Example](Worked-Example) — T03 to T07 and the sample portfolio
- [Troubleshooting](Troubleshooting) — the rejection messages
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
