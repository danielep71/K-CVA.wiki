# 📚 Regulatory Sources

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Register](https://img.shields.io/badge/Register-CRR_%C2%B7_CRR3-1f3a5f?style=flat-square)](#-source-register)
[![Copy](https://img.shields.io/badge/Copy-SHA--256_registered-0969da?style=flat-square)](#-the-copy-and-its-hash)
[![Stage](https://img.shields.io/badge/Stage-Unvalidated_prototype-16324f?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** The [source register](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/README.md#source-register) and [docs/methodology/sources/README.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/sources/README.md) govern; where this page differs, the repository wins.

This page lists the texts K-CVA relies on, the versions that were read, the
copy kept in the repository with its hash and reuse terms, the texts still to
be registered, and the reference classes that decide what an expected value
can prove. Which articles of these texts apply, and from when, is on
[Regulatory Basis](Regulatory-Basis).

**Status on 2026-12-26:** no version, tag or workbook of K-CVA has been
released. Milestone [v0.2.0 — Prototype setup](https://github.com/danielep71/K-CVA/milestone/2)
closed on 2026-12-26; the BA-CVA prototype it ported is **unvalidated**. The
open milestone is [v0.3.0 — Workbook alignment](https://github.com/danielep71/K-CVA/milestone/3).
Two sources are registered, both on 2026-10-24; one of them is copied. No
external implementation and no published worked example is registered, so no
expected value in the repository is a numerical-validation reference.

---

## 📚 Source register

Cite sources by ID: in code `REFERENCE` sections, in the traceability table
and in test cases. Reference values may come only from a source in this
register; a row is added before a new source is cited, and a later version is
a new row, never an edit.

| ID | Role | Source | Version | Status |
| --- | --- | --- | --- | --- |
| `CRR` | Controlling | Regulation (EU) No 575/2013, consolidated text | 26.06.2026, version 021.001 | **Relied on.** Copied: page 1, pages 243 to 246 (Article 162) and pages 580 to 616 (Part Three, Title VI, Articles 381 to 386). Read on 2026-10-24: the article headings of Title VI; Article 382a(1); Article 384 in full, with its formulas and tables as printed; Article 385; Article 386(1) and (3). Formulas and tables are not yet transcribed or checked by the methodology |
| `CRR3` | Controlling (amending act) | Regulation (EU) 2024/1623, OJ L, 19.6.2024 | As published | Read on 2026-10-24 for its date of application (Article 2) and the list of its points amending Title VI. Registered, not copied |

The consolidated CRR has no legal effect, as its first page states; the
authentic text is the one published in the Official Journal. The copy is a
documentation copy, kept so that a citation and its formula can be checked
against the exact version that was read.

### 🔎 The sources one by one

#### 🇪🇺 `CRR`, consolidated text of 26.06.2026

The full consolidated text was retrieved as PDF/A-2a from the Publications
Office, <https://publications.europa.eu/resource/celex/02013R0575-20260626>,
on 2026-10-24: 895 pages. EUR-Lex itself could not be reached from the
environment used. The same address is printed on the template's Params sheet
as "Regulatory source" (cell D17).

Page numbers cited for the CRR are those printed on its pages, for example
*02013R0575 — EN — 26.06.2026 — 021.001 — 611*, not the page's position in
the extract. In the registered copy that line heads each page.

#### 🇪🇺 `CRR3`, Regulation (EU) 2024/1623

Retrieved as XHTML from
<https://publications.europa.eu/resource/celex/32024R1623> on 2026-10-24,
SHA-256 `22715503986fac39f70062c737ad60181358a002f17c36ef5297601dd783dff8`.
It is not copied: its consolidated effect on Title VI is in the `CRR` copy,
and it was read for two facts, its date of application (1 January 2025,
Article 2) and its points (197) to (202) amending Title VI
([Regulatory Basis](Regulatory-Basis#-version-applicability)).

---

## 🔐 The copy and its hash

One file is kept under
[`docs/methodology/sources/`](https://github.com/danielep71/K-CVA/tree/main/docs/methodology/sources):

| Field | Value |
| --- | --- |
| File | `CRR_575-2013_consolidated_2026-06-26_extract_Art162_TitleVI.pdf` |
| Source ID | `CRR` |
| Content | Page 1, pages 243 to 246 (Article 162) and pages 580 to 616 (Part Three, Title VI, Articles 381 to 386, to the start of Part Four), 42 pages |
| Version | 26.06.2026, version 021.001 |
| Retrieved from | <https://publications.europa.eu/resource/celex/02013R0575-20260626> (PDF/A-2a manifestation) |
| Retrieved | 2026-10-24 |
| SHA-256 | `10488f8083c126faa940a4eb8c1a89600a8fe61dbc701fd70378c9583da2d715` |

### ✂️ How the copy was made

- The full text (895 pages, SHA-256
  `6796302ed4213bcba4d4b9b17dc48aefcaf7ef586b875c30c8c71a7689288ecf`) was
  cut with pypdf 6.17.0, which copies pages without changing their content.
- **Checked:** the text of every page (`pdftotext -layout`) equals the same
  page of the full file; pages 611 to 614 rendered at 50 dpi differ from the
  full file only in anti-aliasing (at most 16 of 255 grey levels); the
  formulas of Article 384, which are images absent from the text layer, are
  present on pages 611, 612 and 615.
- **Later version compared, not registered:** the consolidated text dated
  1 January 2027 (version 022.001, 900 pages, SHA-256
  `ce1ae96a5c437a56026584bb1271f63160725c60c08a43f993e84976ad12cbca`). After
  removing soft hyphens and joining lines, its Title VI equals the registered
  version's apart from hyphenation and line breaks.

### ✅ Verifying the copy

From the repository root:

```sh
python -c "import glob,hashlib;[print(hashlib.sha256(open(f,'rb').read()).hexdigest(),f) for f in sorted(glob.glob('docs/methodology/sources/*')) if not f.endswith('README.md')]"
```

The printed hash must equal the registered one. The formulas of Article 384
cannot be checked with a text extractor: open the PDF and read pages 611, 612
and 615 as images.

### 📏 Rules for the copies

| Rule | Why |
| --- | --- |
| Never edit, reformat or replace a copy | Its hash is registered; a changed byte breaks the record |
| A newer version is added as a new file next to the old one, with its own row | The record of what was read stays intact |
| `.gitattributes` keeps the copies out of line-ending normalisation | Git must not rewrite the bytes |
| Copy only what a rule or a scope decision relies on, and only the parts needed | Selected texts only |
| Copy only under the publisher's terms, recorded beside the copy | The copies are not covered by the repository's licence |

---

## ⚖️ Terms of use

The copies are not covered by the repository's MPL-2.0 licence; each stays
under its publisher's terms.

| Publisher | Terms | Checked |
| --- | --- | --- |
| European Union (Publications Office) | Commission Decision 2011/833/EU on the reuse of Commission documents: documents published by the Commission or by the Publications Office on its behalf are available for commercial or non-commercial reuse without charge (Article 4), under conditions that may include acknowledging the source and not distorting the original meaning (Article 6) | Articles 1, 2, 4 and 6 read on 2026-10-24 |

The repository was private when the copy was registered, and making it public
needed the terms checked again. It is public (verified on 2026-10-28), and
the check was made on 2026-10-28 for
[#108](https://github.com/danielep71/K-CVA/issues/108): Articles 2, 4 and 6
were read again (XHTML, SHA-256
`2d5bc877b9a5aad948af21c680aca1d3409f41df5dd0dcc57ef9b1b225f60982`). The copy
is an unedited extract of a text the Publications Office published
(Article 2(1)(a)), with its source, version and retrieval recorded, so public
distribution is within those terms. The repository records this as the
project's reading of the terms, not legal advice.

---

## ⏳ Pending registration

Each of these is to be found and read before a rule relies on it; none is
registered today.

| Text | Why it may be needed |
| --- | --- |
| Regulatory technical standards and guidelines mandated by Title VI, for example under Articles 382(6) and 383a(4) and (5) | Materiality of fair-valued securities financing transactions (Article 382(6)); the SA-CVA regulatory CVA model |
| Commission implementing acts under Article 382(4c) | Third-country equivalence for the intragroup exemptions of Article 382(4), points (aa) and (b) |
| Regulation (EU) 2024/2987 | Its amendments to Article 382(4) and (4c), marked M19 in the consolidated text; part of open decision M4 |
| EBA products (RTS, guidelines, Q&As) | Registered with their own role only when a rule relies on one |
| An external implementation (`IMPL-…`) | The only source of an `independent` reference value; none is registered |

The Basel Framework is deliberately not registered: the maintainer chose the
EU CRR alone as the basis (decision M1).

---

## 🏷️ Reference classes

Every expected value in a test case carries exactly one class
([TEST_CASES.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/TEST_CASES.md#reference-classes)).
Only the first two are numerical-validation references.

| Class | Meaning | Required fields |
| --- | --- | --- |
| `published` | Printed in a registered source, for example a worked example | `source` (a register ID) and an exact `locator` (article, paragraph, table, printed page) |
| `independent` | Computed by an external implementation by another author, registered as a source with an ID starting `IMPL-` | `source` (`IMPL-…`), `locator`, `derivation`, `derived_by` (the implementation and its version) |
| `illustrative` | Shows the format or a behaviour; **not** a validated CVA figure | `derivation` saying why it exists and how the value was obtained |

- A `published` value never cites an `IMPL-` source, and an `independent`
  value always does.
- **A value derived within the project stays `illustrative`**, even from a
  registered text and even when a script under `tests/derivations/` computed
  it.
- Examples are never benchmarks unless their source is registered and the
  value is printed there. Test output reports `illustrative` results
  separately and never as validation.

### 🧪 Where the prototype's expected values stand

The prototype's ten numeric expected values
([`tests/expected/prototype/expected.json`](https://github.com/danielep71/K-CVA/blob/main/tests/expected/prototype/expected.json))
were computed by its own script,
[`tests/derivations/prototype_reference.py`](https://github.com/danielep71/K-CVA/blob/main/tests/derivations/prototype_reference.py),
with 50-digit Decimal arithmetic. The template's README and TestCatalogue
sheets call them "independently derived" and "independent decimal reference
values". Under the classes above they would be `illustrative`: they come from
the same author's reading of Article 384, not from a registered source or an
`IMPL-` implementation. They are kept in an intake schema under
`tests/expected/prototype/`, outside the registered fixture format that the
`test-cases` gate checks, and are labelled unvalidated
([Worked Example](Worked-Example#-the-reference-script), [Test Catalogue](Test-Catalogue)).

### 📏 Tolerance

An actual result `a` matches the expected value `e` when
`|a − e| ≤ max(absolute, relative × |e|)`, with both bounds stated on every
output. The bounds were accepted by the maintainer on 2026-10-24 in #8:

| Reference | `absolute` | `relative` |
| --- | --- | --- |
| `independent` or `illustrative`, full precision | `1e-6` currency units (`1e-9` for a rate, weight or factor, `1e-9` years for a maturity) | `1e-9` |
| `published`, rounded | Half a unit of the last printed digit (printed in thousands → `500`) | `0` |

The prototype's TestCatalogue uses an absolute monetary tolerance of
0.000001 for its numeric cases.

---

## ✍️ How sources are cited

| Where | Form | Example |
| --- | --- | --- |
| Methodology and test cases | Source ID, article and paragraph, printed page | `CRR`, Article 384(2), page 612 |
| Rule IDs | `CRR.<article>[.<paragraph>]` | `CRR.384.3` |
| VBA module header | A `REFERENCE:` line | `CORE_BACVA`: "CRR 26.06.2026, Article 384(1)-(3), printed pp.611-615" |
| VBA procedure comment | Article and page | `Discount`: "Article 384(2), p.613"; `RiskWeight`: "Article 384 Table 1, p.614" |
| Workbook | The Reference column of Params | `Alpha`: "Art.384(2), p.612" |

A supervisory parameter is taken only from a registered controlling text,
recorded with its locator, and never typed in code without a `REFERENCE`.

---

## ⚠️ What is not checked

- **Formulas.** Article 384's formulas are images; no gate reads them, and
  the methodology has not transcribed them. The prototype's reading is in
  [PROTOTYPE.md](https://github.com/danielep71/K-CVA/blob/main/docs/methodology/PROTOTYPE.md).
- **Values against the text.** The `test-cases` gate checks the format of
  registered fixtures and their references, not any value; it never runs a
  calculation.
- **Currency of the register.** Nothing checks that a later consolidated
  version has appeared; a new version is registered by a reviewed change.

---

## 🔗 Related

- [Regulatory Basis](Regulatory-Basis) — the provisions, dates and decisions
- [BA-CVA Overview](BA-CVA-Overview) — the formulas the copy prints
- [Worked Example](Worked-Example) — the prototype's reference values
- [Validation Approach](Validation-Approach) — what a PASS shows
- [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
