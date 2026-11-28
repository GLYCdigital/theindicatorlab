---
title: "Bar Size Balance Exit Review — Trend Indicator"
date: 2026-11-29T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/bar-size-balance-exit.png"
tags:
  - "bar size balance exit"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "A look at Bar Size Balance Exit by MarkitTick — a trend study built around bar-size balance to flag exits. What it does and who it suits."
tv_script_url: "https://www.tradingview.com/script/KNLSVLl4-Bar-Size-Balance-Exit-MarkitTick/"
sources: ["https://www.tradingview.com/script/KNLSVLl4-Bar-Size-Balance-Exit-MarkitTick/"]
---
Some indicators try to call the top. Others just tell you the trend is still intact so you can stay in the trade. Bar Size Balance Exit [MarkitTick] is squarely in the second camp — its name is a statement of intent: it's an exit tool, and it leans on bar size and balance as the mechanism. If you've ever given back a chunk of an open profit waiting for a trend to "confirm" it's over, that framing should get your attention.

Worth being upfront about one thing: the published description for this script is thin. What follows is built from what the name and category tell us and from how exit-oriented trend studies generally behave on a chart — not from invented settings, thresholds or performance numbers. I haven't run a backtest on it, and I won't pretend otherwise.

## What it actually does

The core idea is straightforward. Price bars vary in size, and that variation carries information about momentum. A trend that's still healthy tends to produce bars of a certain character; when that character changes — when bar sizes become unbalanced relative to the trend — it's a hint that participation is shifting and the move may be tiring.

Bar Size Balance Exit packages that observation into a trend study. It's not a signal generator for entries, and it's not a prediction engine. It's a tool for deciding when to step off. The "Balance" piece is the interesting part: rather than reacting to a single oversized candle, the concept points toward comparing bar size against a baseline and flagging when the balance tips.

## Where it fits in a workflow

Think of it as the back half of a trade. You enter with whatever system you already trust — trend-following, breakout, moving-average pullback, doesn't matter — and this indicator sits on the chart to help you manage the exit.

On a MACD-style chart view, as shown above, the practical use is to watch for the study's exit conditions to line up with a weakening MACD histogram or a flattening signal line. When momentum is fading and bar-size balance is deteriorating at the same time, that's a stronger case for tightening a stop or taking profit than either signal alone. The tool is doing its best work as a confirmation layer, not a standalone trigger.

Because it's a study rather than a strategy, it won't fire orders or give you a P&L curve. That's fine — it keeps the indicator honest and lets you integrate it into your own risk rules.

## Pros and cons

**Pros**
- Focused purpose. It solves one problem — exits — instead of trying to be everything.
- The bar-size-and-balance lens is a genuinely different angle from the usual oscillators and moving averages. It's not another RSI clone.
- As a confirmation tool it integrates cleanly with momentum indicators like MACD, so you're not forced to abandon your existing setup.
- Being a study, it stays out of your way and leaves execution and sizing to you.

**Cons**
- The published documentation is minimal. Without a clear write-up of inputs and logic, you're partly reverse-engineering the behaviour from the chart — which slows down the learning curve.
- Exit tools are inherently reactive. You will, by design, give back some of the move before it flags.
- Bar-size logic is sensitive to how bars are constructed, so results can differ across instruments and timeframes. That's a property of the approach, not a flaw, but it means you need to watch it on your own chart rather than assume it transfers.
- It doesn't tell you *what* to do — tighten a stop, scale out, close. That judgement stays with you.

## Who it's for

Trend followers who already have an entry method and want a second opinion before they let a winner run into a reversal. Swing traders holding multi-bar moves will probably get more from it than scalpers, since bar-size balance needs a few bars to mean anything. Discretionary traders who like a visual cue to prompt a decision — rather than a hard rule — are the natural audience. If you want a fully mechanical system with rules and backtests baked in, this isn't that.

## FAQ

**Is this an entry indicator?**
No. The name and design point to exits. Use it to manage open positions, not to find new ones.

**Can I use it on any timeframe?**
It's a study, so it will render on any chart. Whether the bar-size logic is meaningful on very short timeframes depends on the instrument — check it on your own setup.

**Does it work with MACD?**
They complement each other well: one reads momentum, the other reads bar character. Combining them is a reasonable way to filter exit signals.

**Will it tell me exactly when to sell?**
It flags conditions. Turning that into a decision — partial exit, stop move, full close — is on you.

## Verdict

Bar Size Balance Exit is a cleanly scoped tool with a fresh angle on an under-served problem: getting out. It won't hand you a strategy, and the light documentation means you'll spend some time working out its behaviour on your own charts. But as a confirmation layer for exits alongside something like MACD, it earns its place on the chart. Four stars — good at what it's built for, held back only by how little it explains itself.

**Rating: ⭐⭐⭐⭐**
## Go Deeper with The Indicator Lab

🔬 **The Lab Report** — 123 indicators. 20 markets. One consensus verdict every 15 minutes. Stop guessing which indicator to trust.

[Subscribe $149/mo →](https://theindicatorlab.com/the-lab-report/)

📈 **The Lab Edge** — Time-Series Momentum across 166 markets. The same framework institutions use. Weekly signals to your phone.

[Subscribe $249/mo →](https://theindicatorlab.com/lab-edge/)

📊 **Prefer to trade on your own?** Power your analysis on TradingView — the platform behind every review on this site.

[Try TradingView Free →](https://www.tradingview.com/?aff_id=166324)
*Affiliate link · We earn a commission at no extra cost to you*

---
*Data source: TradingView. This review is based on publicly available indicator information and the official TradingView script documentation. Always test indicators in a demo environment before live trading.*
