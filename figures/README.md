# Figures

This folder holds the figures referenced in the LaTeX manuscript.

## How figures are generated

All figures are produced by running `code/etf_strategy_analysis.ipynb`.
They are saved as both `.pdf` (for Overleaf/LaTeX) and `.png` (for preview).

**PDF figures must be uploaded to your Overleaf project** alongside the
`.tex` source files. They are not committed to this repository to avoid
large binary files (see `.gitignore`).

---

## Figure Index

### Main paper figures (referenced in body text)

| Filename | Description | Section |
|----------|-------------|---------|
| `ON_DAY_returns.jpg` | Diagram of CO / OC / CC sub-periods | Sec. 2 |
| `figure_knn_general.jpg` | kNN classification illustration | Appendix D |
| `knn_1_neighbor.png` | kNN k=1 prediction diagram | Appendix D |
| `knn_3_neighbors.png` | kNN k=3 prediction diagram | Appendix D |
| `knn_5_neighbors.png` | kNN k=5 prediction diagram | Appendix D |
| `paper_fig2a_growth_TC_0bps.png` | Portfolio growth at 0 bps (SPY) | Sec. 4 |
| `paper_fig2b_growth_TC_1bps.png` | Portfolio growth at 1 bp (SPY) | Sec. 4 |
| `paper_fig2c_growth_TC_2bps.png` | Portfolio growth at 2 bps (SPY) | Sec. 4 |

### Reviewer-response figures (new appendices)

| Filename | Description | Appendix |
|----------|-------------|---------|
| `reviewer_fig_acf_SPY_Overnight.pdf` | ACF of SPY overnight returns (lags 1–20) | F (ACF) |
| `reviewer_fig_acf_SPY_Daytime.pdf` | ACF of SPY daytime returns (lags 1–20) | F (ACF) |
| `reviewer_fig_acf_SPY_24Hour.pdf` | ACF of SPY 24-hour returns (lags 1–20) | F (ACF) |
| `acf_pair_SPY_XLB.pdf` | Side-by-side ON/DAY ACF for SPY & XLB | F (ACF) |
| `acf_pair_XLE_XLF.pdf` | Side-by-side ON/DAY ACF for XLE & XLF | F (ACF) |
| `acf_pair_XLI_XLK.pdf` | Side-by-side ON/DAY ACF for XLI & XLK | F (ACF) |
| `acf_pair_XLP_XLU.pdf` | Side-by-side ON/DAY ACF for XLP & XLU | F (ACF) |
| `acf_pair_XLV_XLY.pdf` | Side-by-side ON/DAY ACF for XLV & XLY | F (ACF) |
| `reviewer_fig_bootstrap_SPY.pdf` | Bootstrap return distributions for SPY | G (Bootstrap) |
| `reviewer_fig_tail_distribution.pdf` | Overnight fat-tail vs normal distribution | H (Crisis/Tail) |
| `reviewer_fig_crisis_drawdowns.pdf` | Drawdown paths during 4 crisis periods | H (Crisis/Tail) |
| `prof_fig_pair_frequencies.pdf` | Sign-pair frequency bar charts (all 10 ETFs) | I (Pairs/kNN) |
| `prof_fig_knn_vs_k.pdf` | kNN reversal performance vs k (all 10 ETFs) | I (Pairs/kNN) |

---

## Regenerating all figures

Run the following notebook cells in order:

1. **Cells 1–5** — Data loading and return computation
2. **Cell 19** — ACF analysis + bootstrap + crisis/tail figures
3. **Cell 23** — Pair frequency + kNN figures
4. **Cells 25–26** — Individual ETF ACF figures (per-ETF PDFs)

All figures will be saved in your Colab working directory and can be
downloaded as a zip via Cell 22 (`reviewer_outputs.zip`) and
Cell 24 (`prof_outputs.zip`).
