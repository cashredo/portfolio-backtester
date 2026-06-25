# Portfolio Backtester

**Live:** https://portfolio-backtester.netlify.app

Backtest any stock portfolio against real historical data. Enter up to 5 tickers with custom weights, pick a date range, and get a full performance breakdown compared against the S&P 500.

## What it does

- Up to 5 tickers with custom weight allocation (must sum to 100%)
- 1Y / 3Y / 5Y / 10Y date ranges
- Equity curve showing $10,000 grown over time vs SPY benchmark
- Sharpe ratio, CAGR, max drawdown, total return — all computed from scratch
- Optional 50/200-day moving average crossover strategy overlay
- Real historical data via Finnhub (no proxy, no third-party dependency)

## The math

All metrics are implemented by hand:

| Metric | Formula |
|--------|---------|
| CAGR | `(endValue / startValue) ^ (1 / years) − 1` |
| Sharpe ratio | `mean(monthly excess returns) / stddev × √12` |
| Max drawdown | Maximum peak-to-trough decline across the equity curve |
| Monthly return | Weighted sum of each holding's monthly price change |

## Stack

Vanilla JS · Chart.js · Finnhub API
