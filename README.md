# Predicting Gilead's Volatility: Earnings Days, the Daily Range, and Beyond GARCH

Undergraduate Financial Econometrics capstone, Department of Economics, University of San Francisco.
**Author:** Sean Hegede

## Overview

This project asks two questions about Gilead Sciences (GILD) stock:

1. Can daily returns be forecast?
2. If not, can volatility be forecast, and do the earnings calendar and daily price range help?

The short answer is that returns are very hard to predict, while volatility is much more forecastable.

## Main Findings

- **Returns:** An ARMA(4,4) model with lagged market and volatility terms does not beat a constant-mean forecast over a 60-day hold-out.
- **Earnings days:** A HAR regression estimates that an earnings reaction day has about 8.9 times the variance of a comparable ordinary day.
- **Volatility forecasts:** The HAR model with earnings terms (HAR_E) has the lowest RMSE of the eight models compared, in both test windows.

QLIKE gain of HAR_E on GILD (positive means HAR_E is better; p-values in parentheses):

| Benchmark | 2014–2020 | 2020–2026 |
|---|---|---|
| GARCH-t | 0.127 (< 0.001) | 0.122 (0.003) |
| GARCH-t with earnings dates | 0.065 (< 0.001) | 0.021 (0.102) |
| GJR-GARCH with earnings dates | 0.075 (0.008) | 0.027 (0.041) |
| EGARCH with earnings dates | 0.069 (< 0.001) | 0.014 (0.324) |

HAR_E also beats GARCH-t with earnings dates on 11 other stocks in both windows (p < 0.001). It is not a clean sweep: EGARCH is a close competitor.

## Repository Contents

| File | Description |
|---|---|
| `fin_econfinal.ipynb` | R notebook with all code and saved output |
| `fin_econometrics.pdf` | The full paper |

The notebook is organized as follows:

1. **Setup:** packages, price downloads and earnings dates
2. **Data description:** summary statistics, diagnostics, unit root tests and figures
3. **Returns:** ARMA model selection, forecasts and ARMA-GARCH
4. **Volatility functions:** rolling GARCH-type and HAR models, loss functions and tests
5. **Volatility results:** GILD and the 11 other stocks
6. **Volatility figures**

## Data

- **Prices and volume:** Yahoo Finance, via `quantmod` (GILD, S&P 500, IBB, VIX and the comparison stocks)
- **Earnings dates:** SEC EDGAR 8-K filings with Item 2.02; filings after 4 pm New York time count for the next session
- **Sample:** the return analysis runs through October 30, 2026, and the volatility analysis through November 27, 2026

The data are downloaded when the notebook runs, so no data files are needed.

**Comparison stocks:** UNH, MDT, TMO, SYK, KO, PEP, JPM, WMT, HD, CAT and IBM. XOM is also in the code but is dropped because it has too few Item 2.02 filings.

## How to Run

**Requirements:** R (developed with 4.2.2), Jupyter with the [IRkernel](https://irkernel.github.io/).

Install the packages once from R:

```r
install.packages(c("quantmod", "rugarch", "httr", "jsonlite"))
```

Then open `fin_econfinal.ipynb` and run the cells in order. The first cell asks for a name and email, which the SEC requires to identify automated requests.

**Notes**

- The rolling model fits are the slowest step. Forecasts are cached as `.rds` files, so delete those files to refit from scratch.
- Yahoo Finance can revise historical adjusted prices, so results from a new run may differ slightly from the paper.

## Limitations

- The variance measure uses the overnight gap and daily high-low range, not intraday data.
- HAR_E assumes the earnings date is known in advance.
- The specification was developed on GILD, so the GILD results may be optimistic.
- Before the final run, the rule for preferring HAR_E was a significant win over GARCH-t with earnings dates in 2020–2026. It did not meet that rule (p = 0.102).
