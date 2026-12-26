# 📥 Inputs

<p align="center">

[![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)](Home)
[![Tables](https://img.shields.io/badge/Input_tables-5_%2B_Params-217346?style=flat-square)](#-the-input-tables)
[![Contract](https://img.shields.io/badge/Contract-Strict_typed_input-0969da?style=flat-square)](#-rules-common-to-every-table)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/contracts/PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/contracts/PROTOTYPE.md) and [`src/core/CORE_BACVA.bas`](https://github.com/danielep71/K-CVA/blob/main/src/core/CORE_BACVA.bas) govern; where this page differs, the repository wins.

This page lists every input of the prototype workbook, cell by cell and column
by column: what each accepts, which drop-down list it has, and every rule the
engine applies before it calculates. It also says what the workbook
**assumes** rather than checks, because those assumptions are the caller's
responsibility. The sample values are the template's synthetic portfolio.

**Status on 2026-12-26:** no version, tag or workbook has been released;
v0.2.0 closed on 2026-12-26. The input contract is the prototype's intake
contract, kept as delivered and **unvalidated**: it does not close the open
methodology decisions M4 to M7 ([Regulatory Basis](Regulatory-Basis)).
Milestone v0.3.0 will change the input layout, not the rules
([Workbook Guide](Workbook-Guide#-planned-layout-v030)).

---

## 🧭 What the engine needs

The BA-CVA of Article 384 needs, per counterparty, its Table 1 sector and
credit quality and the EAD and effective maturity of each of its netting sets;
for the full BA-CVA it also needs the eligible hedges. The prototype takes all
of them **as supplied**: it computes no exposure, derives no maturity, rates no
counterparty and decides no eligibility.

| Data | Where | Who decides it |
| --- | --- | --- |
| Calculation date, reporting currency | Params `E7:E8` | The user |
| Confirmation that amounts are in the reporting currency | Params `E9` | The user (attestation) |
| Counterparty sector and credit quality (Table 1) | Counterparties | The caller; the tool does not rate or map internal ratings |
| EAD including collateral | NettingSets | The caller (Title II, Chapter 6, Sections 3 to 6) |
| Effective maturity | NettingSets | The caller (Article 162 as modified by Article 384) |
| Whether the netting set uses IMM | NettingSets | The caller; drives the discount factor |
| In scope of Article 382 | NettingSets | The caller (attestation, must be `Y`) |
| Eligible single-name hedges and their relationship | SingleNameHedges | The caller (Article 386; attestation, must be `Y`) |
| Eligible index hedges and constituents | IndexHedges, IndexConstituents | The caller (attestation, must be `Y`) |

---

## ⚙️ Params

Only three cells are inputs. Header row 6, editable cells pale yellow.

| Cell | Code | Template value | Rule | Error if broken |
| --- | --- | --- | --- | --- |
| `E7` | `AsOfDate` | 2026-11-08 | Required; numeric (an Excel date); from 2025-01-01 to 2026-12-31 inclusive | `Calculation date required.` · `Calculation date must be an Excel date.` · `Prototype supports dates from 2025-01-01 through 2026-12-31.` |
| `E8` | `ReportingCcy` | `EUR` | Exactly three characters, all `A`–`Z` (uppercase) | `Currency error.` (cell error) · `Enter a three-letter uppercase reporting currency.` |
| `E9` | `CurrencyConfirmed` | `Y` | Must equal `Y` | `Confirm all amounts are already in reporting currency.` |

The date window is the prototype's own (its contract: 2025 to 2026); CRR3,
on which Article 384 rests, applies from 1 January 2025. A date outside the window
raises error `vbObjectError + 2049`; every other input error raises
`vbObjectError + 2048`. The currency code is only checked for its form: it is
not compared with a list of ISO codes, and no amount is converted.

### Reference values (read-only)

Rows 10 to 14 show the constants of Article 384 for reference. The engine
does **not** read them: the values are constants in `CORE_BACVA`
([How It Works](How-It-Works#-constants)).

| Code | Description | Value | Reference shown |
| --- | --- | --- | --- |
| `Alpha` | Exposure scaling factor | 1.4 | Art.384(2), p.612 |
| `Rho` | Inter-counterparty correlation | 0.5 | Art.384(2), p.612 |
| `DS` | CVA discount scalar | 0.65 | Art.384(2)-(3), pp.611,615 |
| `Beta` | Unhedged capital floor weight | 0.25 | Art.384(2), p.611 |
| `IndexFactor` | Index risk-weight multiplier | 0.7 | Art.384(2), p.614 |

### Table 1 on Params

Rows 19 to 27 show the sector codes and the Table 1 risk weights the engine
applies, with descriptions. The engine maps `CQS1_3` to the first column and
both `CQS4_6` and `UNRATED` to the second.

| Code | Sector (as described on Params) | CQS 1–3 | CQS 4–6 or unrated |
| --- | --- | --- | --- |
| `SOV` | Central governments, central banks, qualifying MDBs / IOs | 0.5 % | 2.0 % |
| `PSE` | Regional / local governments and public sector entities | 1.0 % | 4.0 % |
| `FIN` | Financial sector entities, including promotional lenders | 5.0 % | 12.0 % |
| `IND` | Basic materials, energy, industrials, agriculture, manufacturing, mining | 3.0 % | 7.0 % |
| `CONS` | Consumer goods/services, transport/storage, admin/support | 3.0 % | 8.5 % |
| `TECH` | Technology and telecommunications | 2.0 % | 5.5 % |
| `HEALTH` | Health care, utilities, professional and technical activities | 1.5 % | 5.0 % |
| `OTHER` | Other sectors | 5.0 % | 12.0 % |

The descriptions are short labels; classify a counterparty against the text
of Table 1 itself ([Risk Weights and Hedges](Risk-Weights-and-Hedges)).

---

## 📏 Rules common to every table

These rules come from the contract and from the checks in `CORE_BACVA` and
`M_Main.ReadTable`.

| Topic | Rule |
| --- | --- |
| **Which rows are read** | The whole data body of the sheet's table. A row whose cells are all empty or empty text is skipped; a row with any value, or any cell error, is read and validated in full, so a partly filled row is rejected rather than lost |
| **Cells outside the table** | Ignored; they are not input records |
| **Identifiers** | Text cells, trimmed of leading and trailing spaces, not blank; matched case-insensitively. A number typed as an ID (for example `123` stored as a number) is rejected with `Expected text code or identifier.`: format the column as text or prefix with an apostrophe |
| **Uniqueness** | Each ID is unique within its table; constituent IDs are unique within their index. Duplicates are found with `StrComp` in text mode, the same comparison used to match keys (#223): IDs that differ only by letter case, or by characters the Windows locale treats as equal (full-width letters, a soft hyphen, a ligature, hiragana against katakana), count as the same ID |
| **Foreign keys** | Every `CounterpartyID` of NettingSets and SingleNameHedges must exist on Counterparties; every `IndexID` of IndexConstituents must exist on IndexHedges. Otherwise `Unknown identifier: <ID>` |
| **Codes** | Uppercase and exact: `FIN`, not `fin` or `Fin`. Sector, credit quality, relationship and the Y/N flags are compared exactly, after trimming |
| **Numbers** | Must be typed numbers. Text that looks like a number (`"10000000"`), Boolean values and blank cells are rejected; a cell error is rejected |
| **Negative numbers** | Always rejected (`<label>: negative value.`) |
| **Zero** | Allowed only for EAD; every maturity, hedge notional and constituent weight must be positive (`<label>: positive value required.`) |
| **Currency and scale** | Every amount in the reporting currency of Params, in units of one currency, unscaled |
| **Failure** | All or nothing: the first error stops the run, no partial result is written, and Checks shows that one error |

Text and numeric cells of other kinds are also refused: a name or code must
be text, so a counterparty name typed as a number fails too.

---

## 🏦 The input tables

### Counterparties — `tblCounterparties`

| Column | Header | Type | Allowed values | Drop-down |
| --- | --- | --- | --- | --- |
| C | CounterpartyID | Text | Unique, non-blank | — |
| D | Name | Text | Non-blank | — |
| E | Sector | Code | `SOV`, `PSE`, `FIN`, `IND`, `CONS`, `TECH`, `HEALTH`, `OTHER` | Yes |
| F | Credit quality | Code | `CQS1_3`, `CQS4_6`, `UNRATED` | Yes |

- At least one counterparty is required, and **every counterparty must have at
  least one netting set** (`Counterparty without a netting set.`).
- An unknown quality gives `Invalid credit quality.`; an unknown sector
  `Invalid sector code.` The quality is checked first.
- `UNRATED` takes the same weight as `CQS4_6`. A counterparty without an
  external rating takes the unrated column unless an internal-rating mapping
  is approved by the competent authority; the caller applies any such mapping
  and enters the resulting code.

Sample: `BANK` (Bank A, `FIN`, `CQS1_3`) and `TECH` (Technology B, `TECH`,
`CQS1_3`).

### NettingSets — `tblNettingSets`

| Column | Header | Type | Rule | Drop-down |
| --- | --- | --- | --- | --- |
| C | NettingSetID | Text | Unique, non-blank | — |
| D | CounterpartyID | Text | Must exist on Counterparties | — |
| E | EAD (rep ccy) | Number | ≥ 0; zero allowed | — |
| F | Maturity (years) | Number | > 0 | — |
| G | IMM (Y/N) | Code | `Y` or `N` | Yes (`Y,N`) |
| H | In scope (Y/N) | Code | Must be `Y` | Yes (`Y,N`) |

- **EAD** is the counterparty credit risk exposure value of the netting set,
  **including collateral**, as the caller calculated it.
- **Maturity** is the effective maturity under Article 162 as modified by
  Article 384. The engine applies no cap: Article 384 caps the effective
  maturity at the longest contractual remaining maturity in the netting set
  instead of five years, and that cap is the caller's.
- **IMM** = `Y` gives a supervisory discount factor of 1 (a netting set under
  Title II, Chapter 6, Section 6); `N` gives (1 − e^(−0.05·M)) / (0.05·M).
  Any other value: `IMM must be Y or N.`
- **In scope** must be `Y` for every row (`Confirm Article 382 scope for every
  netting set.`): the tool does not apply the scope rules or exemptions of
  Article 382, so the caller confirms each netting set, and leaves out the
  ones not in scope.

Sample: `NS1` (`BANK`, 10,000,000, 3, `N`, `Y`) and `NS2` (`TECH`, 5,000,000,
2, `Y`, `Y`). Error labels: `EAD`, `Netting-set maturity`.

### SingleNameHedges — `tblSingleNameHedges`

An empty table, with an empty IndexHedges table, selects the **reduced**
BA-CVA formula (no eligible hedges).

| Column | Header | Type | Rule | Drop-down |
| --- | --- | --- | --- | --- |
| C | HedgeID | Text | Unique, non-blank | — |
| D | CounterpartyID | Text | Must exist on Counterparties: the counterparty hedged | — |
| E | Reference sector | Code | Table 1 sector of the reference name | Yes |
| F | Reference quality | Code | `CQS1_3`, `CQS4_6`, `UNRATED` | Yes |
| G | Maturity (years) | Number | > 0: remaining maturity of the hedge | — |
| H | Notional (rep ccy) | Number | > 0: protection bought | — |
| I | Relationship | Code | `DIRECT`, `RELATED`, `SECTOR` | Yes |
| J | Eligible (Y/N) | Code | Must be `Y` | Yes (`Y,N`) |

- **Relationship** encodes the three cases of Article 386(3)(a): `DIRECT`
  (the counterparty itself, correlation 1.0), `RELATED` (a legally related
  name, 0.8) and `SECTOR` (same sector and region, 0.5). Other values give
  `Invalid Article 386(3)(a) relationship.`
- **Notionals are positive**: the prototype takes protection-bought hedges
  only. A sold-protection position cannot be entered.
- **Eligible** must be `Y` (`Hedge eligibility must be confirmed.`); the tool
  does not test eligibility under Article 386(1).
- The engine discounts each hedge with its own maturity:
  (1 − e^(−0.05·M)) / (0.05·M).

Sample: `H1` (`BANK`, `FIN`, `CQS1_3`, 3, 2,000,000, `RELATED`, `Y`). Error
labels: `Single-name maturity`, `Single-name notional`.

### IndexHedges — `tblIndexHedges`

| Column | Header | Type | Rule | Drop-down |
| --- | --- | --- | --- | --- |
| C | IndexID | Text | Unique, non-blank | — |
| D | Weighted maturity (years) | Number | > 0 | — |
| E | Full notional (rep ccy) | Number | > 0 | — |
| F | Eligible (Y/N) | Code | Must be `Y` | Yes (`Y,N`) |

- **One row per index.** Positions in the same index are pre-aggregated by the
  caller: the full notional, and the notional-weighted residual maturity. The
  engine discounts that aggregate maturity; it does not aggregate rows.
- Every index needs constituents on IndexConstituents whose weights sum to 1;
  an index with none fails with `Index constituent weights must sum to 1.`
- **Eligible** must be `Y` (`Index eligibility must be confirmed.`).

Sample: `IDX1` (4, 1,000,000, `Y`). Error labels: `Index maturity`,
`Index notional`.

### IndexConstituents — `tblIndexConstituents`

| Column | Header | Type | Rule | Drop-down |
| --- | --- | --- | --- | --- |
| C | IndexID | Text | Must exist on IndexHedges | — |
| D | ConstituentID | Text | Non-blank; unique within its index | — |
| E | Sector | Code | Table 1 sector | Yes |
| F | Credit quality | Code | `CQS1_3`, `CQS4_6`, `UNRATED` | Yes |
| G | Weight | Number | > 0 and ≤ 1, as a decimal (0.6, shown as 60.00 %) | — |

- **All constituents are required**, and the weights of one index must sum to
  1 within 1E-10. Weights are never normalised: a sum of 0.9 is an error, not
  a rescaling.
- The index risk weight is 0.7 × Σ(weight × Table 1 risk weight of the
  constituent).
- Every constituent row is validated, including a row whose index does not
  exist (`Unknown identifier`), before any index is aggregated.
- Errors: `Constituent weight exceeds 1.`, `Duplicate index constituent.`,
  `Index constituent weights must sum to 1.`; label `Constituent weight`.

Sample: `IDX1` / `NAME1` (`FIN`, `CQS1_3`, 0.6) and `IDX1` / `NAME2` (`TECH`,
`CQS1_3`, 0.4), giving an index risk weight of 0.7 × (0.6 × 5 % + 0.4 × 2 %)
= 2.66 %.

---

## 🔢 Order of the checks

The engine stops at the first error, so the message you see depends on the
order in which `CORE_BACVA.Calculate` checks:

1. At least one counterparty and one netting set.
2. The IDs of Counterparties, NettingSets, SingleNameHedges and IndexHedges,
   table by table: among the rows before the first blank or non-text ID, a
   duplicate (reported at the earliest row that repeats an earlier one); then
   that first blank or non-text ID.
3. Counterparties, row by row: ID, name, then the sector and quality codes
   (a blank code first, then the quality, then the sector).
4. NettingSets, row by row: counterparty key, EAD, maturity, IMM, in scope.
5. Every counterparty has a netting set.
6. SingleNameHedges, row by row: counterparty key, reference quality and
   sector, maturity, notional, relationship, eligibility.
7. IndexConstituents, row by row: index key, quality and sector, weight,
   weight ≤ 1, constituent ID, duplicate.
8. IndexHedges, row by row: maturity, notional, eligibility, weight sum.

Params is checked before all of these, by `M_Main`, before any table is read.

---

## 🙋 What remains the caller's responsibility

The contract states it plainly: the caller supplies EAD including collateral,
effective maturity following Article 162 as modified by Article 384, correct
classifications, only in-scope transactions and eligible hedges, all in one
reporting currency at a scale of one currency unit. The workbook checks the
**form** of these inputs and the attestations, not their **substance**:

- no FX conversion and no check that amounts are really in `ReportingCcy`;
- no statutory maturity cap and no derivation of effective maturity;
- no transaction-scope decision under Article 382 and no exemption;
- no hedge-eligibility test under Article 386(1) and no check of the stated
  relationship;
- no rating, no internal-rating mapping and no check of the sector chosen;
- no aggregation of several positions in the same index.

The prototype is intended for small review portfolios: identifiers are sorted
once and searched by bisection, but each index sums its constituents by
scanning the constituent table.

---

## 🔗 Related

- [Outputs and Checks](Outputs-and-Checks) — what a run writes
- [Troubleshooting](Troubleshooting) — every error message and its fix
- [Risk Weights and Hedges](Risk-Weights-and-Hedges) — Table 1, Table 2 and Article 386
- [Regulatory Basis](Regulatory-Basis) — scope decisions and open questions
- [Workbook Guide](Workbook-Guide) · [Home](Home)
