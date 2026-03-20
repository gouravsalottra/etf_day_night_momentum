# Paper Source Files

## Files

| File | Description |
|------|-------------|
| `main_mdpi_original.tex` | Original manuscript as first submitted |
| `main_mdpi_revised.tex` | Revised manuscript addressing both reviewers' comments |
| `reviewer_response.tex` | Point-by-point response letter to reviewers |

## What changed between original and revised

### New material added (not in original)

| Addition | Location in revised manuscript |
|----------|-------------------------------|
| ACF analysis subsection — Table 2, Figures 3–8 | Section 2.1 |
| Slippage / bid-ask clarification paragraph | Section 4 |
| Data construction clarification (adjusted prices, no missing data) | Section 2 |
| 24-hour strategy comparison subsection — Table in Sec. 10.1 | Section 10.1 |
| Institutional / regulatory / strategy-design implications | Section 10 |
| Out-of-sample justification | Section 10 |
| Future research expanded to stocks, commodities, forex | Section 10 |
| **Appendix F:** Stationary Bootstrap — Tables F1–F2, Figure F1 | Appendix F |
| **Appendix G:** Crisis & Tail Analysis — Tables G1–G2, Figures G1–G2 | Appendix G |
| **Appendix H:** Sign-Pair Frequencies & kNN Sensitivity — Tables H1–H2, Figures H1–H2 | Appendix H |

### Corrections and style fixes

| Fix | Detail |
|-----|--------|
| 12 wrong ACF table cell values (XLP, XLU, XLV, XLY rows) | Corrected to notebook output |
| 3 wrong significance labels in ACF table | XLU ON, XLP DAY, XLY DAY → "not sig." |
| Wrong overnight ACF range in prose | "–0.012 (XLP)" → "–0.017 (XLU)" |
| Wrong MA(1) coefficient range | "+0.04 to +0.12" → "+0.02 to +0.09" |
| 16 Markdown `**bold**` markers | Replaced with `\textbf{}` throughout |
| Table 11 caption | Added "7 profitable" |
| Duplicate organization paragraph | Removed |
| Introduction sentence order | 1 bp before 2 bps, counts added |

## How to compile

You need the **MDPI LaTeX template** files. Download from:
https://www.mdpi.com/authors/latex

Place the `Definitions/` folder alongside the `.tex` files, then:

```bash
pdflatex main_mdpi_revised.tex
bibtex main_mdpi_revised
pdflatex main_mdpi_revised.tex
pdflatex main_mdpi_revised.tex
```

Or compile directly in **Overleaf** by uploading:
- `main_mdpi_revised.tex`
- `references.bib`
- All figure PDFs from the `figures/` folder
- The MDPI `Definitions/` folder

## Reviewer response letter

`reviewer_response.tex` is a standalone document. Compile with:

```bash
pdflatex reviewer_response.tex
```

It requires only standard LaTeX packages (`geometry`, `xcolor`, `booktabs`,
`mdframed`, `hyperref`) — no MDPI class needed.
