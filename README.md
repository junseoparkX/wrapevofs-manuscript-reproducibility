# WrapEvoFS manuscript reproducibility

[![Reproducibility checks](https://github.com/junseoparkX/wrapevofs-manuscript-reproducibility/actions/workflows/reproducibility.yml/badge.svg)](https://github.com/junseoparkX/wrapevofs-manuscript-reproducibility/actions/workflows/reproducibility.yml)
[![Software release](https://img.shields.io/badge/software-v0.3.0-2f6f8f)](https://github.com/junseoparkX/wrapevofs-package/releases/tag/v0.3.0)
[![PyPI](https://img.shields.io/pypi/v/wrapevofs.svg)](https://pypi.org/project/wrapevofs/)

This repository contains the submission manuscript, Supplementary Information,
non-identifying aggregate source data, deterministic figure builders, formal
locking-rule documentation, and validation records for **WrapEvoFS enables
auditable feature compression with regret-constrained representative locking**.

The maintained Python implementation is available from the
[WrapEvoFS software repository](https://github.com/junseoparkX/wrapevofs-package),
[GitHub Release v0.3.0](https://github.com/junseoparkX/wrapevofs-package/releases/tag/v0.3.0),
and [PyPI](https://pypi.org/project/wrapevofs/0.3.0/).

The current manuscript is **v21, 2 December 2026**. It reports how a development-score tolerance guides the selection of one representative feature set and quantifies the change in held-out discrimination after compression.

## Submission files

- [Main article, illustrated PDF](manuscript/v21/WrapEvoFS_v21_Manuscript.pdf) and [editable Word document](manuscript/v21/WrapEvoFS_v21_Manuscript.docx). The PDF has 22 pages, five figures and two tables.
- [Supplementary Information, PDF](manuscript/v21/WrapEvoFS_v21_Supplementary.pdf) and [editable Word document](manuscript/v21/WrapEvoFS_v21_Supplementary.docx). The PDF has 65 pages, 29 supplementary figures and 33 supplementary tables.
- [v21 LaTeX bundle](manuscript/v21/WrapEvoFS_v21_LaTeX.zip), [build instructions](manuscript/v21/README.md) and [file checksums](manuscript/v21/SHA256SUMS).
- [Source Data](manuscript/source/documentation/submission/WrapEvoFS_Source_Data.xlsx): display-indexed reference source data; new S32 and S33 observations are supplied in their separate CSV folders.
- [Calibration inputs, results, and portable script](manuscript/source/supplementary_data/tolerance_calibration/): candidate masks/development scores and all-policy results without participant records.
- [Protocol-defined seed-bank comparison](manuscript/source/supplementary_data/seed_bank_reproducibility/): frozen protocol/code, all 108 pairs, both scorers, and independent reconstruction for S33.
- [v20 analysis and document manifest](manuscript/source/CURRENT_MANUSCRIPT.json) and [archived validation records](manuscript/source/documentation/).
- [Display map](manuscript/source/documentation/DISPLAY_MAP.md) and [figure-source manifest](manuscript/source/documentation/FIGURE_SOURCE_DATA_MANIFEST.csv): claim-to-display and display-to-source mappings.

## Repository structure

```text
manuscript/v21/               current PDFs, Word documents and LaTeX source
manuscript/source/            v20 documents and the underlying analysis archive
|-- main.tex, supplementary_information.tex
|-- main.pdf, supplementary_information.pdf
|-- sections/                 manuscript text
|-- figures/                  publication assets
|-- tables/                   LaTeX table sources
|-- scripts/                  deterministic builders and validators
|-- supplementary_data/       non-identifying aggregate source data
|-- revision_outputs/         aggregate locking and presentation audits
|-- documentation/            analysis and validation records
`-- regret_locking_formalization/
                               propositions, proofs, complexity, and crosswalks
```

One-time editing utilities and duplicate working CSVs have been removed from
the current tree. Exact historical CSV paths resolve through
[the canonical-source alias map](manuscript/source/documentation/AGGREGATE_PATH_ALIASES.json).
All manuscript PDFs, artwork, canonical results and scientific audit records remain preserved.
Earlier states remain in Git history.

## Reproduce and validate

See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for environment setup, manuscript
build commands, deterministic validators, and figure-rebuild entry points.
[DATA_BOUNDARIES.md](DATA_BOUNDARIES.md) defines the included aggregate materials
and the controlled data that are not redistributed.

The repository supports independent manuscript compilation and regeneration of
figures backed by the included aggregate sources. Raw-to-result reproduction for
controlled datasets additionally requires authorized source access and the
source-specific preprocessing described in the manuscript.

The formal locking result concerns empirical score-gap feasibility within a
supplied finite candidate bank; its interpretation is stated in the manuscript.

## Citation and licensing

Citation metadata are provided in [CITATION.cff](CITATION.cff). The companion
software is distributed under the BSD 3-Clause License. Manuscript text,
figures, tables, and aggregate research artifacts are not covered by the
software license; see [LICENSE_STATUS.md](LICENSE_STATUS.md).

The opt-in `calibrate_tolerance` API is available in software v0.3.0. Reference benchmarks retain their recorded v0.2.0 implementation and defaults.
