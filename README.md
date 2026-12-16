# Pairs Trading and Statistical Arbitrage Engine

Screens stocks for cointegration, builds a hedge-ratio spread, trades its z-score, and tunes entry and exit thresholds with a grid search and a random-forest surrogate.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Pairs-Trading-Stat-Arb-Engine/blob/main/Pairs_Trading_Stat_Arbitrage_Engine.ipynb)

## Data

Daily adjusted closes from Yahoo Finance, 2020 to 2024, for KO, PEP, MCD, SBUX, AAPL and MSFT.

## What is inside

- Engle-Granger cointegration tests on every pair, plus a Johansen test helper
- OLS hedge ratio, spread and z-score
- Long below −entry, short above +entry, flat inside the exit band
- A grid search over entry/exit thresholds ranked by final return and Sharpe
- A `RandomForestRegressor` that predicts strategy return from thresholds and spread statistics

## Results from the saved run

- No pair passes the cointegration test at 5%; the notebook trades AAPL/MSFT anyway.
- The best grid point (entry 1.2, exit 0.7) turns $1 into $2.32 with a Sharpe of 1.07, in sample.

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `statsmodels`, `scikit-learn` and `matplotlib`.

## Known limitations

- The hedge ratio, z-score mean and standard deviation are fit on the full sample, so the backtest uses future information.
- Positions are not lagged: a signal on day t earns day t's return.
- The two legs are independent: the strategy only ever buys stock 1 or shorts stock 2, never both, and ignores the hedge ratio.
- Thresholds are chosen on the same data used to report performance.
- The ML section computes `pct_change` on a spread that crosses zero, and it raises an error in the saved run.

## License

MIT
