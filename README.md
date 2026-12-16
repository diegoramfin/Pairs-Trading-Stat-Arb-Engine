# Pairs Trading and Statistical Arbitrage Engine

Screens stocks for cointegration, trades the spread of the strongest pair with a rolling hedge ratio, and tunes entry and exit thresholds with a grid search and a random-forest surrogate. Pairs and thresholds are chosen on 2020–2022 and tested on 2023–2024.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Pairs-Trading-Stat-Arb-Engine/blob/main/Pairs_Trading_Stat_Arbitrage_Engine.ipynb)

## Data

Daily adjusted closes from Yahoo Finance, 2020 to 2024, for KO, PEP, MCD, SBUX, AAPL and MSFT. 2020–2022 is the training period and 2023–2024 the test period.

## What is inside

- Engle-Granger cointegration tests on every pair (log prices, training period) and a Johansen trace test on the chosen pair
- A 120-day rolling hedge ratio and 60-day rolling z-score, both using only past data
- Long the spread (long stock 1, short β × stock 2) below −entry, short it above +entry, close inside the exit band, traded the next day
- Returns per dollar of gross exposure
- A grid search over entry/exit thresholds on the training period
- A random forest fit to the grid's Sharpe ratios that recommends thresholds, scored out of sample

## Results from the saved run

- No pair is cointegrated at 5% in 2020–2022. KO/PEP is the closest (Engle-Granger p = 0.062; the Johansen trace statistic is 12.4 against a 15.5 critical value), so it is the pair traded.
- The grid search and the random forest both choose entry 3.0, exit 2.0 (training Sharpe 1.25).
- Out of sample (2023–2024) those thresholds return −0.3% with a Sharpe of −0.04 and a 3.2% max drawdown: the training-period edge does not carry over.

## Running it

Open the notebook in Colab and run all cells. It needs `yfinance`, `statsmodels`, `scikit-learn` and `matplotlib`.

## Known limitations

- With six stocks there is no strongly cointegrated pair, so the result is a test of the method rather than a tradable strategy. A larger universe screened by sector would be the next step.
- No transaction costs or borrow fees.
- Thresholds at the edge of the grid (entry 3.0) suggest the grid could be widened.

### Fixed in this version

- The hedge ratio and z-score were fit on the full sample; they are now rolling and use only past data.
- Positions were not lagged; signals are now traded the next day.
- The two legs were independent (only ever long stock 1 or short stock 2); both legs now trade together using the hedge ratio.
- Thresholds are chosen on the training period and reported on the test period.
- The ML section no longer computes returns on a spread that crosses zero, and it runs without errors.

## License

MIT
