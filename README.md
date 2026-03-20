# ETF Day/Night Momentum Strategies

> **A Comparative Analysis of Overnight vs. Daytime Static and Momentum Strategies Across Sector ETFs**
>
> Gourav Salotra, Tharunya Katikireddy, Yaswanth Anumolu, Eugene Pinsky
> Department of Computer Science, Metropolitan College, Boston University
> *Submitted to the Journal of Risk and Financial Management (JRFM)*

---

## Overview

This repository contains all code, data-loading scripts, and paper source files for our study of overnight vs. daytime trading strategies applied to **10 U.S. sector ETFs** over a **27-year period (1999–2025)**.

The central finding is that **temporal decomposition** — splitting the 24-hour trading day into an overnight sub-period (close-to-open) and a daytime sub-period (open-to-close) — is the primary source of exploitable alpha, not the specific momentum or reversal signal logic applied to those sub-periods.

---

## Key Results at a Glance

| Metric | Value |
|--------|-------|
| Sample period | Jan 1999 – Dec 2025 |
| ETFs studied | SPY, XLB, XLE, XLF, XLI, XLK, XLP, XLU, XLV, XLY |
| Strategies evaluated | 24 (all overnight/daytime combinations) |
| Best strategy (gross) | (Long, Reversal) — avg $61,385 from $100 across 10 ETFs |
| Best 24-hour CC strategy | CC-Reversal L/S — avg $758 from $100 (~80× less) |
| Bootstrap (B=1000, L=10) | S#18 beats buy-and-hold >95% of replications in 6/10 ETFs |
| GFC Sharpe — S#18 | +0.943 vs buy-and-hold –0.200 |
| COVID Sharpe — S#18 | +1.265 vs buy-and-hold +0.377 |
| Overnight excess kurtosis | 17–46 across ETFs (100–124 extreme days vs 18 expected) |
| Profitable at 0 bps | 42 / 240 strategy-ETF combinations |
| Profitable at 1 bp | 13 / 240 |
| Profitable at 2 bps | 7 / 240 |

---

## Repository Structure

```
etf_day_night_momentum/
│
├── README.md                        ← This file
├── .gitignore
├── requirements.txt                 ← Python dependencies
│
├── code/
│   └── etf_strategy_analysis.ipynb  ← Main Colab notebook (all computations)
│
├── paper/
│   ├── main_mdpi_original.tex       ← Original submitted manuscript
│   ├── main_mdpi_revised.tex        ← Revised manuscript (post-review)
│   └── reviewer_response.tex        ← Point-by-point response to reviewers
│
├── data/
│   └── README.md                    ← Data sources and download instructions
│
├── figures/
│   └── README.md                    ← Figure descriptions and filenames
│
├── results/
│   └── README.md                    ← Summary of computed output tables
│
└── docs/
    └── strategy_glossary.md         ← Glossary of all 24 strategies
```

---

## The 10 ETFs

| Ticker | Sector |
|--------|--------|
| SPY | S&P 500 (broad market benchmark) |
| XLB | Materials |
| XLE | Energy |
| XLF | Financials |
| XLI | Industrials |
| XLK | Technology |
| XLP | Consumer Staples |
| XLU | Utilities |
| XLV | Healthcare |
| XLY | Consumer Discretionary |

---

## The 24 Strategies

Each strategy is a pair **(overnight position, daytime position)** where each position is one of: `Long`, `Short`, `Cash`, `Inertia` (momentum), or `Reversal`. See [`docs/strategy_glossary.md`](docs/strategy_glossary.md) for full formulas.

The two most important strategies:

- **Strategy #1 — (Long, Cash):** Always long overnight, cash during the day. Pure overnight momentum capture.
- **Strategy #18 — (Long, Reversal):** Always long overnight; daytime position reverses overnight direction. The best broadly profitable strategy.

---

## How to Run

### Option 1 — Google Colab (recommended)

1. Open [`code/etf_strategy_analysis.ipynb`](code/etf_strategy_analysis.ipynb) in Google Colab
2. Run all cells top to bottom
3. Data is fetched automatically from Yahoo Finance via `yfinance`

### Option 2 — Local Jupyter

```bash
# Clone the repo
git clone https://github.com/gouravsalottra/etf_day_night_momentum.git
cd etf_day_night_momentum

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook code/etf_strategy_analysis.ipynb
```

> **Note on data source:** The paper uses WRDS/CRSP data. The notebook uses Yahoo Finance (`yfinance`) as a freely accessible alternative that produces materially identical results over the same sample period.

---

## Notebook Contents

The notebook is organised into the following computation blocks:

| Block | Description |
|-------|-------------|
| **Data loading** | Downloads OHLC data for all 10 ETFs, 1999–2025 |
| **Return computation** | Computes overnight ($R^{CO}$), daytime ($R^{OC}$), and 24-hour ($R^{CC}$) returns |
| **24 strategy engine** | Evaluates all 24 strategies at 0, 1, 2, 3, 5 bps transaction costs |
| **Performance tables** | Final balances, Sharpe ratios, Sortino ratios, volatility, max drawdown |
| **Trade count analysis** | Total trades and trades/day per strategy per ETF |
| **Return efficiency** | Computes Return Efficiency Index for all strategies |
| **ACF analysis** | Lag-1 autocorrelations and Ljung-Box tests for all 30 series |
| **Stationary bootstrap** | B=1000, L=10 bootstrap confidence intervals and beat-BH percentages |
| **Crisis analysis** | Strategy performance during dot-com, GFC, COVID, rate-shock periods |
| **Tail distribution** | Excess kurtosis, extreme-day counts, Jarque-Bera tests |
| **24-hour CC comparison** | Applies identical signals to undivided CC returns (proves decomposition is the alpha source) |
| **Sub-period pair analysis** | Frequencies of (+,+), (+,−), (−,+), (−,−) sign pairs |
| **kNN sensitivity** | Reversal strategy performance for k=1,3,5,7,9 |
| **Figure generation** | All paper figures saved as PDF and PNG |

---

## Paper

The manuscript is submitted to the **Journal of Risk and Financial Management (JRFM)**, MDPI.

- `paper/main_mdpi_original.tex` — Original submission
- `paper/main_mdpi_revised.tex` — Revised version addressing reviewer comments
- `paper/reviewer_response.tex` — Full point-by-point response letter

Compile with `pdflatex` using the MDPI document class. The `Definitions/` folder from the MDPI LaTeX template must be present in the same directory.

---

## Dependencies

See [`requirements.txt`](requirements.txt). Key packages:

| Package | Purpose |
|---------|---------|
| `yfinance` | ETF price data download |
| `pandas` | Data manipulation |
| `numpy` | Numerical computation |
| `matplotlib` | Figure generation |
| `statsmodels` | ACF, Ljung-Box, bootstrap |
| `scipy` | Statistical tests (Jarque-Bera) |

---

## Citation

If you use this code or data in your research, please cite:

```bibtex
@article{salotra2025etf,
  title   = {A Comparative Analysis of Overnight vs. Daytime Static and
             Momentum Strategies Across Sector ETFs},
  author  = {Salotra, Gourav and Katikireddy, Tharunya and
             Anumolu, Yaswanth and Pinsky, Eugene},
  journal = {Journal of Risk and Financial Management},
  year    = {2025},
  note    = {Under review}
}
```

---

## License

Code is released under the **MIT License**. See [`LICENSE`](LICENSE) for details.

Paper text and figures are copyright the authors. They may not be reproduced without permission.

---

## Contact

- Gourav Salotra — gourav15@bu.edu
- Eugene Pinsky (corresponding) — epinsky@bu.edu
- Department of Computer Science, Metropolitan College, Boston University
