# Data

## Source

The paper uses **WRDS (Wharton Research Data Services) / CRSP** daily price data.

- URL: https://wrds-www.wharton.upenn.edu/
- Database: CRSP Daily Stock File
- Fields used: `date`, `openprc` (open price), `prc` (adjusted close price)
- Adjustment: Split- and dividend-adjusted prices throughout

## Sample

| Property | Value |
|----------|-------|
| Start date | January 1, 1999 |
| End date | December 19, 2025 |
| Trading days | 6,782 |
| Missing observations | None |

## ETFs

All nine Select Sector SPDR ETFs were launched in **December 1998**, making
January 1999 a clean and complete start date with no listing gap.

| Ticker | Full Name | Launch Date |
|--------|-----------|-------------|
| SPY | SPDR S&P 500 ETF Trust | Jan 1993 |
| XLB | Materials Select Sector SPDR | Dec 1998 |
| XLE | Energy Select Sector SPDR | Dec 1998 |
| XLF | Financial Select Sector SPDR | Dec 1998 |
| XLI | Industrial Select Sector SPDR | Dec 1998 |
| XLK | Technology Select Sector SPDR | Dec 1998 |
| XLP | Consumer Staples Select Sector SPDR | Dec 1998 |
| XLU | Utilities Select Sector SPDR | Dec 1998 |
| XLV | Health Care Select Sector SPDR | Dec 1998 |
| XLY | Consumer Discretionary Select Sector SPDR | Dec 1998 |

## Free Alternative (used in the notebook)

The notebook fetches data via **Yahoo Finance** using `yfinance`, which is
freely available without a WRDS subscription. The two sources produce
materially identical results over the 1999–2025 period.

```python
import yfinance as yf
tickers = ['SPY','XLB','XLE','XLF','XLI','XLK','XLP','XLU','XLV','XLY']
raw = yf.download(tickers, start='1999-01-01', end='2025-12-20',
                  auto_adjust=True)
```

## Return Definitions

For each trading day $d_i$ with open price $O_i$ and adjusted close price $C_i$:

| Return | Formula | Description |
|--------|---------|-------------|
| $R_i^{CO}$ | $(O_i - C_{i-1}) / C_{i-1}$ | **Overnight** (close-to-open) |
| $R_i^{OC}$ | $(C_i - O_i) / O_i$ | **Daytime** (open-to-close) |
| $R_i^{CC}$ | $(C_i - C_{i-1}) / C_{i-1}$ | **24-hour** (close-to-close) |

These satisfy the compounding identity:
$$1 + R_i^{CC} = (1 + R_i^{CO})(1 + R_i^{OC})$$

## Raw Data Files

Raw data files (CSV) are **not committed to this repository** because they are
either covered by WRDS licensing or can be freely regenerated in seconds via
the notebook. See `.gitignore`.

To regenerate all data, run the first two cells of
`code/etf_strategy_analysis.ipynb`.
