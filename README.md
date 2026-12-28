# kh-nbc-trmg-oscal

[NIST OSCAL](https://pages.nist.gov/OSCAL/) encoding of the National Bank of Cambodia technology-risk guidelines, published for consumption by GRC tooling, auditors, and compliance automation pipelines.

Two guideline versions are published:

- **2026** — *Technology and Cyber Risk Management Guidelines (TCRMG)*, January 2026 (current).
- **2019** — *Technology Risk Management Guidelines (TRMG)*, July 2019 (superseded).

A cross-version diff is also published so BFIs upgrading from the 2019 posture to the 2026 posture can see exactly what changed.

The OSCAL conversion scripts were written by **Baden Hughes** (<baden.hughes@gmail.com>). The AWS Compliance Center — Cambodia listing was also used as supporting material.

## Contents of this repository

| File | OSCAL kind | Scope |
|---|---|---|
| `tcrmg-2026-catalog.json` | `catalog` | Every compliance requirement in the 2026 TCRMG. 10 chapters, 5 appendices, 459 controls. |
| `tcrmg-2026-profile.json` | `profile` | Full-baseline selection over the 2026 catalog. |
| `tcrmg-2026-resolved-profile.json` | resolved `catalog` | 2026 profile materialised into a resolved catalog. |
| `trmg-2019-catalog.json` | `catalog` | Every section / sub-section of the 2019 TRMG as discrete controls (35 controls across 6 chapters, plus appendices). |
| `trmg-2019-profile.json` | `profile` | Full-baseline selection over the 2019 catalog. |
| `trmg-2019-resolved-profile.json` | resolved `catalog` | 2019 profile materialised. |
| `diff-2019-to-2026.md` | Markdown report | Human-readable cross-version diff. |
| `diff-2019-to-2026.json` | JSON report | Machine-readable cross-version diff. |
| `tcrmg-2026-structure.json` / `trmg-2019-structure.json` | intermediate | Pre-OSCAL structured dump from the PDF extractor, useful if you want to re-shape the data without re-parsing the PDF. |

Current cross-version diff summary: **442 added, 18 removed, 17 changed, 0 unchanged.** The 2026 TCRMG is effectively a rewrite of the 2019 TRMG, not an incremental revision — treat it as a new baseline.

## Source documents

- Landing page: <https://nbc.gov.kh/en/publications/guidelines-it-policy>
- 2026 PDF: <https://nbc.gov.kh/files/publications/guidelines-it-policy/en/National_Bank_of_Cambodia_TCRMG_2026.pdf>
- 2019 PDF: <https://nbc.gov.kh/files/publications/guidelines-it-policy/en/NBC-Risk-Management-Guidelines-July%202019.pdf>

The 2026 TCRMG supersedes the 2019 TRMG and defines compliance requirements for Cambodian Banks and Financial Institutions (BFIs). Appendices from each source are preserved as OSCAL `back-matter/resources`.

## OSCAL mapping

Both catalogs target **OSCAL 1.1.2**.

### 2026 TCRMG

| TCRMG element | OSCAL element | Notes |
|---|---|---|
| Document | `catalog` | Deterministic UUIDv5 |
| Chapter *N* | `catalog/groups/*` (`class: chapter`) | `props.label = N` |
| Section *N.M* | `catalog/groups/groups/*` (`class: section`) | `props.label = N.M` |
| Compliance requirement *N.M.X* | `control` (`class: TCRMG`) | `id = tcrmg26-N.M.X`, `props.label = N.M.X` |
| Requirement body text | `control/parts[name=statement]` | Normalised prose |
| Section / chapter narrative | `parts[name=overview]` | Attached to the enclosing group |
| Appendix *N* | `back-matter/resources/*` | Prose preserved verbatim |

Chapters 7–10 of the 2026 TCRMG are structurally flat (requirements numbered `N.0.X` without any `N.M` section headers). A single implicit section `N.0` is synthesised for these chapters so the OSCAL shape stays uniform.

### 2019 TRMG

The 2019 document is prose-heavy and does not use per-requirement numbering. Each leaf numbered heading becomes one control:

| TRMG element | OSCAL element | Notes |
|---|---|---|
| Chapter *N* | `catalog/groups/*` (`class: chapter`) | `props.label = N` |
| Section *N.M* (no sub-headings) | `catalog/groups/groups/*` + one `control` holding the whole body | `id = trmg19-N.M` |
| Sub-section *N.M.K* | `control` inside the enclosing section group | `id = trmg19-N.M.K` |
| Chapter 7 (Appendix) | `back-matter/resources/*` | Each 7.x becomes one resource |

Control ID prefixes (`tcrmg26-`, `trmg19-`) are deliberately distinct so a single OSCAL workspace can carry both versions side-by-side without identifier clashes.

## Using these artefacts

### Pick your starting point

- Need the full set of 2026 obligations? → `tcrmg-2026-resolved-profile.json`.
- Need the control list only? → `tcrmg-2026-catalog.json`.
- Have an existing 2019 mapping and need to migrate? → `diff-2019-to-2026.md`.

### Mapping back to the source PDF

Every control carries two props relevant for traceability:

- `label` — the dotted section identifier (e.g. `3.5.4`) exactly as it appears in the published PDF.
- `source-page` — the 1-based page number in the source PDF where that requirement starts.

### Tailoring the baseline

The published profiles are full baselines. To derive a tailored overlay, import the catalog in your own profile and narrow the `include-controls` selector. Examples:

- **Cloud-outsourcing overlay** — select controls under TCRMG chapters 6.1 (Cloud Computing) and 7 (Technology Service Outsourcing).
- **Customer personal data overlay** — select chapter 9 only.
- **Payment card overlay** — select chapter 5.5 (Payment Cards) plus relevant chapter 4 cybersecurity controls.

## Validation

```bash
# JSON Schema validation (requires https://github.com/usnistgov/OSCAL)
oscal-cli validate tcrmg-2026-catalog.json
oscal-cli validate tcrmg-2026-profile.json
oscal-cli validate tcrmg-2026-resolved-profile.json
oscal-cli validate trmg-2019-catalog.json
oscal-cli validate trmg-2019-profile.json
oscal-cli validate trmg-2019-resolved-profile.json
```

## Determinism

Every UUID in these files is a UUIDv5 derived from a fixed namespace and the source content. Rebuilding from the same source PDFs produces byte-identical output, so the SHA-256 of any file in this repository is a stable identifier for the specific artefact.

## Licensing and attribution

### Source documents (NBC)

The source documents — the *Technology and Cyber Risk Management Guidelines* (2026) and the *Technology Risk Management Guidelines* (2019) — are published by the **National Bank of Cambodia** and remain the property of the NBC. All rights to the underlying text, structure, and content of those documents are reserved by the NBC. Nothing in this repository grants any licence over the NBC-authored material; it is reproduced in derived form solely to enable machine-readable compliance tooling.

Authoritative sources:

- <https://nbc.gov.kh/en/publications/guidelines-it-policy>
- <https://nbc.gov.kh/files/publications/guidelines-it-policy/en/National_Bank_of_Cambodia_TCRMG_2026.pdf>
- <https://nbc.gov.kh/files/publications/guidelines-it-policy/en/NBC-Risk-Management-Guidelines-July%202019.pdf>

### OSCAL encoding (this repository)

The OSCAL artefacts in this repository — the catalog / profile / resolved-profile / diff files and this README — are licensed under the MIT License:

> MIT License
>
> Copyright (c) 2026 Baden Hughes
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

The MIT grant applies **only** to the derived encoding and this documentation; it does **not** extend to the underlying NBC-authored text.

### Trademarks

"National Bank of Cambodia" and "NBC" are referenced solely to identify the authoritative source of the guidelines. No endorsement by the NBC is implied.
