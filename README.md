# Time series models on the S&P 500

Worked examples of simple time series models, applied to daily S&P 500 returns. Each notebook introduces one method, fits it, checks the residuals and tests it out of sample.

## Notebooks

Read them in order; each builds on the one before.

| Notebook | Method | What it shows |
|---|---|---|
| [01_ar_model](01_ar_model.ipynb) | AR(p) | Stationarity, lag selection, residual checks, one-step forecasts |
| [02_ma_model](02_ma_model.ipynb) | MA(q) | Modelling shocks instead of returns; why MA(1) ≈ AR(1) here |
| [03_arma_model](03_arma_model.ipynb) | ARMA, ARIMA | Choosing (p, q), spotting overfitting, forecasting prices |
| [04_arch_model](04_arch_model.ipynb) | ARCH, GARCH | Engle's LM test, volatility forecasts, comparison with the VIX |
| [05_t_mixture](05_t_mixture.ipynb) | Student-t mixture | Modelling the shape of the return distribution |

## Main findings

- **Returns are barely predictable.** AR, MA and ARMA all find a small reversal from one day to the next, but none beats the historical mean out of sample.
- **Volatility is predictable.** ARCH and GARCH clearly beat a constant-variance forecast. GARCH(1, 1) does it with 4 parameters, against 13 for ARCH(11).
- **The VIX explains future volatility better than GARCH does**, but it is too high on average.
- **Returns have fat tails.** A Student-t mixture describes their distribution well, but for forecasting it matters more to know *when* volatility is high.

## Data and setup

- **Data:** daily closes for the S&P 500 (`^GSPC`) and the VIX (`^VIX`), downloaded from Yahoo Finance with `yfinance`. No data files are needed.
- **Returns:** daily log returns in percent.
- **Period:** January 2000 to 11 December 2026. The end date is fixed so that reruns match the text.
- **Split:** the first 80% (to 20 July 2021) is for training, the last 20% for testing. Parameters are not re-estimated during the test period.

## Run it

Developed with Python 3.12.

```bash
git clone https://github.com/andreay3/time-series-explore.git
cd time-series-explore
pip install -r requirements.txt
jupyter lab
```

These notebooks are for learning, not investment advice.
