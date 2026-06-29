# Modern Portfolio Theory Optimizer — Efficient Frontier

A mean-variance portfolio optimizer built from scratch: traces the full efficient frontier via convex optimization, solves for the max-Sharpe (tangency) portfolio, draws the Capital Market Line, and — critically — backtests the resulting weights **out-of-sample** rather than just showing a historical fit.

## Problem

Most efficient frontier tutorials stop at "here's the frontier, isn't it pretty." This project goes further: it tests whether mean-variance optimization actually adds value going forward, not just in-sample.

## Approach

1. **Data** — 5 years of daily prices for a diversified multi-asset universe (equities, bonds, gold, REITs, international, credit) via `yfinance`, plus a live risk-free rate from FRED.
2. **Efficient frontier** — for each target return, solve a convex quadratic program (`cvxpy`) minimizing portfolio variance subject to long-only and budget constraints. Sweeping target returns traces the full frontier.
3. **Max-Sharpe portfolio** — solved via SLSQP (the Sharpe ratio isn't convex, so this needs nonlinear optimization), validated to sit on the efficient (upper) branch of the frontier.
4. **Monte Carlo visualization** — 10,000 randomly weighted portfolios fill the frontier's interior, visually proving the frontier is the true boundary of achievable risk-return combinations.
5. **Out-of-sample backtest** — fit on the first 80% of history, apply those weights to the unseen final 20%, and compare against naive equal-weight.

## Key Results

- The frontier correctly forms the expected "bullet" shape, with a monotonically increasing efficient (upper) branch.
- The max-Sharpe portfolio sits exactly on that efficient branch, as theory predicts.
- **Out-of-sample, the optimized portfolio did not reliably beat equal-weight** — a well-documented real-world phenomenon (mean-variance optimization is highly sensitive to noisy historical mean-return estimates). This is reported honestly rather than cherry-picked.

## Visualizations

| Efficient Frontier + Monte Carlo | Allocation | Out-of-Sample Backtest |
|---|---|---|
| ![frontier](images/efficient_frontier.png) | ![pie](images/allocation_pie.png) | ![oos](images/oos_backtest.png) |

## How to Run

1. Open `efficient_frontier_optimizer.ipynb` in Google Colab.
2. (Optional) Get a free FRED API key at fred.stlouisfed.org and paste it into the `FRED_API_KEY` variable for a live risk-free rate — otherwise a reasonable fallback is used.
3. Run all cells top to bottom. Change `TICKERS` to analyze a different asset universe.
4. Install dependencies locally with: `pip install -r requirements.txt`

## Core Concepts Demonstrated

- Mean-variance optimization (Markowitz)
- Convex quadratic programming
- Sharpe ratio maximization / tangency portfolio
- Capital Market Line
- Out-of-sample validation and the well-known instability of mean-return estimation

## Potential Extensions

- Ledoit-Wolf covariance shrinkage to reduce estimation noise
- Black-Litterman to blend market-implied returns with subjective views
- Resampled (Michaud) efficient frontier for more robust weight estimates
- Rolling-window re-optimization to see how weights drift over time

## Tech Stack

Python · NumPy · Pandas · SciPy · CVXPY · Matplotlib · yfinance · fredapi

---
*Built as part of a quantitative finance portfolio targeting quant research / trading internships.*
