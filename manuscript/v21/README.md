# WrapEvoFS v21

The [illustrated manuscript](WrapEvoFS_v21_Manuscript.pdf) contains five figures and two tables. The [Supplementary Information](WrapEvoFS_v21_Supplementary.pdf) contains methods S1.1–S1.18, figures S1–S29 and tables S1–S33. Both PDFs were typeset with pdfLaTeX.

The [editable manuscript](WrapEvoFS_v21_Manuscript.docx) and [editable supplement](WrapEvoFS_v21_Supplementary.docx) include the figures and tables. [Figure 3](WrapEvoFS_v21_Fig3_preview.png) is cropped from page 12 of the manuscript.

## Build the PDFs

With TeX Live, latexmk and BibTeX installed, run each command in its indicated directory.

| Directory | Command | Document |
| --- | --- | --- |
| [source](source/) | `latexmk -pdf review.tex` | Illustrated manuscript |
| [supplementary_source](supplementary_source/) | `latexmk -pdf supplementary_information.tex` | Supplementary Information |

The [LaTeX bundle](WrapEvoFS_v21_LaTeX.zip) includes the same sources, bibliographies, tables and figure files. To check the distributed copies, run `sha256sum -c SHA256SUMS` from this directory. The study's [aggregate analysis archive](../source/supplementary_data/) contains the data behind the reported estimates.
