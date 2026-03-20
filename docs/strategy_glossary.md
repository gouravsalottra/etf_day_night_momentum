# Strategy Glossary

All 24 strategies evaluated in the paper, with exact return formulas.

## Notation

| Symbol | Meaning |
|--------|---------|
| $R_i^{CO}$ | Overnight return on day $d_i$ |
| $R_i^{OC}$ | Daytime return on day $d_i$ |
| $R_i$ | Full-day strategy return on day $d_i$ |
| $\text{s}(x)$ | Sign function: +1 if $x \geq 0$, −1 otherwise |

---

## Group 1 — Single Sub-Period Static

| # | Strategy | Formula |
|---|----------|---------|
| 1 | **(Long, Cash)** — Always long overnight, cash daytime | $R_i = R_i^{CO}$ |
| 2 | **(Short, Cash)** — Always short overnight, cash daytime | $R_i = -R_i^{CO}$ |
| 3 | **(Cash, Long)** — Cash overnight, always long daytime | $R_i = R_i^{OC}$ |
| 4 | **(Cash, Short)** — Cash overnight, always short daytime | $R_i = -R_i^{OC}$ |

---

## Group 2 — Combined Static (Both Sub-Periods)

| # | Strategy | Formula |
|---|----------|---------|
| 5 | **(Long, Long)** — Buy-and-hold equivalent | $R_i = (1+R_i^{CO})(1+R_i^{OC})-1$ |
| 6 | **(Short, Short)** — Always short both sub-periods | $R_i = (1-R_i^{CO})(1-R_i^{OC})-1$ |
| 7 | **(Short, Long)** — Short overnight, long daytime | $R_i = (1-R_i^{CO})(1+R_i^{OC})-1$ |
| 8 | **(Long, Short)** — Long overnight, short daytime | $R_i = (1+R_i^{CO})(1-R_i^{OC})-1$ |

---

## Group 3 — Single Sub-Period Dynamic (Inertia / Reversal)

| # | Strategy | Formula |
|---|----------|---------|
| 9 | **(Cash, Inertia)** — Daytime follows overnight direction | $R_i = \text{s}(R_i^{CO}) \cdot R_i^{OC}$ |
| 10 | **(Cash, Reversal)** — Daytime reverses overnight direction | $R_i = -\text{s}(R_i^{CO}) \cdot R_i^{OC}$ |
| 11 | **(Inertia, Cash)** — Overnight follows previous daytime direction | $R_i = \text{s}(R_{i-1}^{OC}) \cdot R_i^{CO}$ |
| 12 | **(Reversal, Cash)** — Overnight reverses previous daytime direction | $R_i = -\text{s}(R_{i-1}^{OC}) \cdot R_i^{CO}$ |

---

## Group 4 — Combined Dynamic (Both Sub-Periods)

| # | Strategy | Formula |
|---|----------|---------|
| 13 | **(Inertia, Inertia)** | $R_i = [1+\text{s}(R_{i-1}^{OC})R_i^{CO}][1+\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 14 | **(Inertia, Reversal)** | $R_i = [1+\text{s}(R_{i-1}^{OC})R_i^{CO}][1-\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 15 | **(Reversal, Inertia)** | $R_i = [1-\text{s}(R_{i-1}^{OC})R_i^{CO}][1+\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 16 | **(Reversal, Reversal)** | $R_i = [1-\text{s}(R_{i-1}^{OC})R_i^{CO}][1-\text{s}(R_i^{CO})R_i^{OC}]-1$ |

---

## Group 5 — Static Overnight + Dynamic Daytime

| # | Strategy | Formula |
|---|----------|---------|
| 17 | **(Long, Inertia)** | $R_i = [1+R_i^{CO}][1+\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 18 | ⭐ **(Long, Reversal)** — Best broadly profitable strategy | $R_i = [1+R_i^{CO}][1-\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 19 | **(Short, Inertia)** | $R_i = [1-R_i^{CO}][1+\text{s}(R_i^{CO})R_i^{OC}]-1$ |
| 20 | **(Short, Reversal)** | $R_i = [1-R_i^{CO}][1-\text{s}(R_i^{CO})R_i^{OC}]-1$ |

---

## Group 6 — Dynamic Overnight + Static Daytime

| # | Strategy | Formula |
|---|----------|---------|
| 21 | **(Inertia, Long)** | $R_i = [1+\text{s}(R_{i-1}^{OC})R_i^{CO}][1+R_i^{OC}]-1$ |
| 22 | **(Reversal, Long)** | $R_i = [1-\text{s}(R_{i-1}^{OC})R_i^{CO}][1+R_i^{OC}]-1$ |
| 23 | **(Inertia, Short)** | $R_i = [1+\text{s}(R_{i-1}^{OC})R_i^{CO}][1-R_i^{OC}]-1$ |
| 24 | **(Reversal, Short)** | $R_i = [1-\text{s}(R_{i-1}^{OC})R_i^{CO}][1-R_i^{OC}]-1$ |

---

## Transaction Cost Model

For each day, a per-trade cost $\alpha$ (in bps) is subtracted for each
position change. If a strategy makes $k$ trades on day $i$, the net return is:

$$R_i^{\text{net}} = R_i^{\text{gross}} - k \cdot \alpha$$

The compounded effect over $N$ days with $k$ trades/day is:

$$B_N = 100 \cdot \left[(1+r)(1-\alpha)^k\right]^N$$

where $r$ is the average daily gross return. This is why even small costs
$(\alpha = 0.0001)$ over $N = 6{,}782$ days destroy most of the gross return.

---

## Key Performance Summary (avg. across 10 ETFs, 0 bps)

| # | Strategy | Avg. Final Value |
|---|----------|-----------------|
| 18 | (Long, Reversal) | $61,385 |
| 16 | (Reversal, Reversal) | $20,536 |
| 1 | (Long, Cash) | $1,022 |
| 5 | (Long, Long) — Buy & Hold | $519 |
| 8 | (Long, Short) | $377 |
| 3 | (Cash, Long) | $64 |
