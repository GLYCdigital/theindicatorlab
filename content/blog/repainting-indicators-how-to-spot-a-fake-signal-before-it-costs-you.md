---
title: "Repainting Indicators — How to Spot a Fake Signal Before It Costs You"
description: "Repainting indicators show perfect historical signals and miss live ones. The 10-second bar-replay test that exposes a repainter before it costs you."
date: 2026-11-30
draft: false
type: blog
image: "/screenshots/zig-zag.png"
tags:
  - repainting
  - indicator testing
  - tradingview
  - bar replay
  - indicator reliability
author: "The Indicator Lab"
---

## The Screenshot That Lied

You've seen the pitch. A chart covered in arrows, every one of them sitting within a candle of a major top or bottom. Buy here, sell there, repeat. It looks like a printer for money.

Then you install it. The arrows on live bars fire late, fire on the wrong side, or disappear entirely by the time the candle closes.

That's not bad luck. That's **repainting**, and it's the single most common way indicator vendors inflate their track record. The historical chart isn't a backtest — it's a redraw. Every time a new bar forms, the script goes back and rewrites what it previously displayed, because it was using data that didn't exist yet when the signal "fired."

If you can't tell a repainter from an honest indicator, every other part of your process is built on sand. Here's how to catch one in about ten seconds.

## Real-Time Values vs. Historical Values

Every Pine Script indicator has two lives.

**Historical life:** the script runs over bars that already closed. It knows the high, low, close, and can peek at what came after if the code asks it to.

**Real-time life:** the script runs on the forming bar. It only knows what has happened so far. The close is provisional. The high can still be exceeded.

A well-built indicator produces the same value in both lives once the bar closes. A repainter produces a beautiful value in historical life and a jittery, late, or absent value in real-time life. The gap between those two is the lie.

This is why backtests on repainting scripts look incredible and forward tests look average. You're not testing the same signal.

## The 10-Second Test: Bar Replay

You don't need a spreadsheet. You need TradingView's bar replay and one finger on the arrow key.

1. Open the chart, load the indicator, and note the last 3–4 signals it shows.
2. Enter **Bar Replay** and rewind to a point just before one of those signals.
3. Step forward **one bar at a time**.
4. Watch the most recent signal as each new bar prints.

If the arrow appears, disappears, changes color, slides to a different bar, or flips direction as you step forward — it repaints. A non-repainting indicator will place a signal on a closed bar and leave it there forever.

Do this on three or four different signals, not one. Some scripts only repaint during low-volatility stretches or around swing points, and a single clean example proves nothing.

![Zig Zag indicator on a TradingView chart](/screenshots/zig-zag.png)

## Indicators That Repaint by Design

Some repainting isn't a bug. It's the nature of the calculation, and the vendor should say so.

**ZigZag** is the classic example. It draws a line between swing highs and lows — but a swing high is only confirmed after price turns down. Until then, the last leg keeps extending and redrawing. Every ZigZag-based "buy the breakout" signal repaints by construction. The [Zig Zag review](/reviews/zig-zag/) covers this in detail: the pattern is useful for structure, useless as a live trigger.

**Divergence detectors** are the second offender. A divergence needs two swing points, and the second one isn't a swing point until price has already moved away. Most [divergence scanners](/reviews/divergence-detector-universal/) confirm late or repaint their lines as new highs form. The honest ones only print after confirmation and accept the lag.

**Pivot-based systems, support/resistance mappers, and any script using `ta.pivothigh()` / `ta.pivotlow()`** fall into the same bucket. The pivot is mathematically defined by bars to its right. There is no way around the wait.

And then there's the outright cheat: `request.security()` with `lookahead_on`. That lets a script read a higher timeframe's future bar. It's a legitimate tool in rare cases and a fabrication engine in most. If you see it in a paid script's source, assume the chart is decorative.

## Two Indicators That Don't Repaint

For contrast, load [SuperTrend](/reviews/supertrend/) and watch the same test. The flip level is calculated from ATR and the prior bar's band. Once a bar closes, the level is locked. Step forward and it doesn't move.

![SuperTrend indicator on a TradingView chart](/screenshots/super-trend.png)

Same with the [Squeeze Momentum Indicator](/reviews/squeeze-momentum-indicator/). It's a fixed-length momentum histogram — the historical values are what they are.

![Squeeze Momentum indicator histogram](/screenshots/squeeze-momentum-indicator.png)

That doesn't make them accurate. It makes them **honest**. An honest indicator can still lose money. A dishonest one can't be evaluated at all.

## How to Trade Something That Repaints

If you like a repainting tool's logic — ZigZag structure, divergence, pivots — don't throw it out. Change when you act.

- **Wait for the close.** Only take signals on confirmed bars. If the signal is on the bar that just closed, it's real. If it's on the forming bar, it's a guess.
- **Re-check after the close.** Screenshot the signal at the close and compare it an hour later. If it moved, you have your answer.
- **Force confirmation in code.** If you're editing Pine, gate your alerts with `barstate.isconfirmed`. It's one line and it removes an entire class of fake fill.
- **Demand the live track record.** A vendor who shows only historical charts is showing you the redraw, not the signal.

## Bottom Line

The test costs ten seconds. The alternative costs you a funded account.

Before any indicator earns a place on your chart, rewind the bars and watch the last signal behave in real time. If it holds still, you can judge it on its merits. If it flinches, you're not looking at a signal — you're looking at a story about one.

Every review on this site runs that test before we assign a rating. Start with [SuperTrend](/reviews/supertrend/) or the [Squeeze Momentum Indicator](/reviews/squeeze-momentum-indicator/) to see what a stable signal looks like, then hold everything else to the same standard.
