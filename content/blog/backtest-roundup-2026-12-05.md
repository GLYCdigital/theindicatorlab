---
title: "Weekly Backtest Roundup (Dec 05, 2026)"
description: "Backtest results for 18 trading indicators across 4 asset classes. 102 total tests. Top performer: EMA Ribbon (+12.3% CAGR)."
date: 2026-12-05
draft: false
type: blog
image: "/images/til-og-default.png"
tags:
  - backtest roundup
  - trading indicators
  - quantitative analysis
  - strategy testing
  - tradingview
author: "The Indicator Lab"
---

We run weekly backtests on 18+ trading indicators across stocks, crypto, forex, and futures — 5 years of historical data, real execution, no curve-fitting. Here's what this week's numbers say.

## The Numbers

| Metric | Value |
|--------|-------|
| Indicators tested | 18 |
| Total backtests | 102 |
| Profitable tests | 65 / 102 (64%) |
| Average CAGR | +1.6% |
| Average Sharpe | -0.10 |

## Top Performers (by Sharpe Ratio)

| # | Strategy | Asset | CAGR | Sharpe | Win Rate | Profit Factor | Trades |
|---|----------|-------|------|--------|----------|--------------|--------|
| 1 | EMA Ribbon | QQQ | +12.3% | 0.68 | 37.5% | 3.70 | 16 |
| 2 | Ichimoku Cloud | QQQ | +10.7% | 0.68 | 42.1% | 2.51 | 19 |
| 3 | Volume Spike Breakout | ETH | +9.3% | 0.66 | 54.8% | 2.43 | 31 |
| 4 | Whale Liquidity / Absorption Profil | ETH | +9.3% | 0.66 | 54.8% | 2.43 | 31 |
| 5 | Ichimoku Cloud | SPY | +9.6% | 0.65 | 55.6% | 3.49 | 18 |
| 6 | RSI Oversold/Overbought | AAPL | +14.5% | 0.61 | 33.3% | 1.85 | 12 |
| 7 | MACD Crossover | TSLA | +27.6% | 0.56 | 34.7% | 1.64 | 49 |
| 8 | Volume Profile Pro | ETH | +14.6% | 0.50 | 23.7% | 1.35 | 97 |

## Top Performers (by CAGR)

| # | Strategy | Asset | CAGR | Sharpe | Win Rate | Profit Factor | Trades |
|---|----------|-------|------|--------|----------|--------------|--------|
| 1 | MACD Crossover | TSLA | +27.6% | 0.56 | 34.7% | 1.64 | 49 |
| 2 | Volume Profile Pro | ETH | +14.6% | 0.50 | 23.7% | 1.35 | 97 |
| 3 | RSI Oversold/Overbought | AAPL | +14.5% | 0.61 | 33.3% | 1.85 | 12 |
| 4 | EMA Ribbon | BTC | +13.1% | 0.39 | 31.4% | 1.59 | 35 |
| 5 | EMA Ribbon | QQQ | +12.3% | 0.68 | 37.5% | 3.70 | 16 |
| 6 | Ichimoku Cloud | QQQ | +10.7% | 0.68 | 42.1% | 2.51 | 19 |
| 7 | Ichimoku Cloud | SPY | +9.6% | 0.65 | 55.6% | 3.49 | 18 |
| 8 | RSI Oversold/Overbought | QQQ | +9.5% | 0.35 | 45.5% | 2.24 | 11 |

## By Asset Class

- **Stocks** (US equities (SPY, QQQ, AAPL, TSLA)): 58 tests, avg CAGR +2.7%, avg Sharpe -0.07
- **Crypto** (crypto (BTC/USD, ETH/USD)): 35 tests, avg CAGR +0.7%, avg Sharpe 0.08
- **Forex** (forex (EUR/USD, GBP/USD)): 7 tests, avg CAGR -4.3%, avg Sharpe -1.33

## Best in Each Asset Class

**Stocks**: [EMA Ribbon](/backtests/ema-ribbon/) on QQQ — +12.3% CAGR, Sharpe 0.68
**Crypto**: [Volume Spike Breakout](/backtests/volume-spike-breakout/) on ETH — +9.3% CAGR, Sharpe 0.66
**Forex**: [Ichimoku Cloud](/backtests/ichimoku-cloud/) on EURUSD — +0.7% CAGR, Sharpe -0.33

## Underperformers

Not every strategy works everywhere. These combinations struggled this testing period:

| # | Strategy | Asset | CAGR | Sharpe | Win Rate | Profit Factor | Trades |
|---|----------|-------|------|--------|----------|--------------|--------|
| 1 | SuperTrend + ATR Trailing Stop | ETH | -18.2% | -0.79 | 35.9% | 0.89 | 471 |
| 2 | Parabolic SAR | ETH | -20.9% | -0.64 | 31.6% | 0.68 | 76 |
| 3 | Fisher Transform MTF Divergence | ETH | -24.8% | -1.05 | 32.9% | 0.81 | 337 |

## This Week's Takeaway

The gap between the top and bottom performers is widening. Strategies with a clear edge (strong trend following, disciplined exits) continue to compound. Ones without a filter (trading every signal regardless of market regime) are bleeding in choppy conditions.

---

*Backtest period: 5-year historical data. Past performance does not guarantee future results. All tests use long-only entry with standard stop-loss parameters. See individual backtest pages for methodology and full trade logs.*

📊 Browse all backtests at the [Backtest Archive](/backtests/)
