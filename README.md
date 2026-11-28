# Time Series Analysis for Econometrics

This project demonstrates time series analysis methods for econometric modeling.

## Business context

Economic data has properties that make standard time series methods either wrong or incomplete. GDP, inflation, interest rates, and asset prices are rarely stationary. They trend, cointegrate, exhibit volatility clustering, and break structurally when policy changes. Understanding these properties — and the methods designed to handle them — is what separates rigorous economic analysis from curve fitting.

## Project Structure

```
.
├── README.md           # This file
├── article.md         # The article as published
├── 2025-01-17_Time-Series-Analysis-for-Econometrics-bdd9164c4e00.py  # Article code
├── article.mplstyle   # Shared matplotlib style
├── pyproject.toml     # Dependencies (uv)
├── requirements.txt   # Dependencies exported from uv.lock
└── tests/             # Smoke tests
```

## Running

The script is the article's code listing: stationarity and cointegration tests, ARIMA, VAR,
GARCH, error-correction and panel models. It imports `read_csv` from a `data_io` helper module
that is not part of this repository; provide that module (or use `pandas.read_csv`) and the
`gdp_data.csv` / `inflation_data.csv` inputs before running it:

```bash
uv sync
uv run python 2025-01-17_Time-Series-Analysis-for-Econometrics-bdd9164c4e00.py
```

## Econometric Methods

- ADF Test: Tests for unit roots and stationarity
- Cointegration: Tests for long-run equilibrium relationships
- VAR Model: Vector Autoregression for multivariate time series

## Disclaimer

Educational/demo code only. Not financial, safety, or engineering advice. Use at your own risk. Verify results independently before any production or operational use.

## License

MIT — see [LICENSE](LICENSE).