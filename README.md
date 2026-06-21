# Technology, Energy, and Gold Portfolio Analysis

A from-scratch portfolio-allocation study using daily Yahoo Finance data. The notebook compares US technology, US energy, and gold across a baseline period and a 2026 crisis period, then examines how correlations, systematic risk, efficient frontiers, and maximum-Sharpe allocations changed.

## Assets and data

- **XLK** — US technology sector proxy
- **XLE** — US energy sector proxy
- **GLD** — gold proxy
- **^GSPC** — market benchmark for beta
- **^TNX** — 10-year Treasury yield used as the risk-free-rate proxy

The analysis uses:

- Baseline: January 2025 through January 2026
- Crisis: February 2026 through June 2026

## What the notebook covers

- Daily simple returns calculated from prices
- Arithmetic mean return, sample variance, and standard deviation
- Covariance, correlation, and beta calculated explicitly
- Two-asset XLK–XLE portfolios in 1% weight increments
- Three-asset XLK–XLE–GLD portfolios across 5,151 long-only combinations
- Minimum-variance and maximum-Sharpe portfolios
- Baseline and crisis efficient-frontier visualizations
- Written interpretation of the observed changes

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab notebooks\portfolio_efficient_frontier_analysis.ipynb
```

Then use **Run → Run All Cells** in JupyterLab. The notebook downloads fresh market data from Yahoo Finance, so results can change as the available data is revised or extended.

## Methodological note

Reported expected returns are arithmetic daily sample means annualized with 252 trading days. They are not realized CAGRs or forecasts. The crisis sample is short, and maximum-Sharpe weights are highly sensitive to estimated mean returns; outputs should therefore be interpreted as an in-sample analytical exercise rather than investment advice.

