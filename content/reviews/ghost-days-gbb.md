---
title: "Ghost Days Gbb Review — Trend Indicator"
date: 2026-12-08T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/ghost-days-gbb.png"
tags:
  - "ghost days gbb"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Ghost Days [GBB] review: a pattern-matching tool that finds past sessions resembling today and projects their remaining path. Not a direction signal."
tv_script_url: "https://www.tradingview.com/script/yh35tK18-Ghost-Days-GBB/"
sources: ["https://www.tradingview.com/script/yh35tK18-Ghost-Days-GBB/"]
---
Most intraday indicators try to tell you where price is going. Ghost Days [GBB] does something narrower and more honest: it finds past trading days that looked like today so far, then shows what those days actually did for the rest of the session. No projection formula, no fitted curve — just the real remainder of real days that traded on the same symbol.

That restraint is the whole appeal. The author is explicit that the paths are "simply the rest of those days." Whether that's useful to you depends entirely on what you're trying to answer.

## What it actually does

The indicator slices each trading day into 30-minute slots counted from the first bar. For every slot it normalises price relative to the day's open, divided by the median daily range of the last 20 days, so a quiet month and a volatile month can be compared on equal footing. Volume so far is also tracked relative to what's normal for that symbol at that time of day.

Each time a 30-minute slot closes, today's path so far is measured against the same stretch of every day in a pool of up to 250 past days. The distance metric combines the mean squared difference of the paths with the difference in cumulative volume. The twelve closest days become the ghosts. Ties go to the more recent day.

On the chart you get three layers: the three closest days drawn behind today's candles from the open, so you can see why they matched; all twelve days projected ahead from the current price to the day's close; and a soft zone marking where the middle half of those twelve landed, slot by slot. At the day's end there's a bar showing where the middle half closed, with prices written beside it.

## The honest part

The author's own testing is refreshingly unflattering. Range-forecast improvement over randomly picked days was modest on S&P 500 futures, smaller on gold, and direction was flat — when nine or more of the twelve ghosts pointed the same way, the close followed only about half the time. That's a coin flip, stated plainly.

So the tool is not a signal generator. It's a confluence check on *how much day is left*. If your target sits inside the closing bar, days like today reached that zone often enough. If it sits far outside, they mostly didn't — and that's a prompt to rethink the target or the trade. The same logic applies to stops and to the question of whether the session still has a real move in it.

## Settings worth knowing

The Day setting offers "Trading day" (exchange's own session) or "Custom session," where you type in hours and a time zone — start on a full or half hour. Drawing has four switches for the closest days, the other ghosts, the middle-half zone and the end-of-day bar. The card can sit in eight positions or be turned off, in three sizes. Five colour presets plus a custom option.

It runs on intraday charts from 1 to 30 minutes. It needs at least 50 past days, and until then the card reads "Collecting history" — the fix is to move to a higher timeframe like 15 or 30 minutes, since those reach further back. The author notes 50 to 100 past days were enough in testing and beyond 250 added nothing.

## Limitations that matter

How far back the script can reach depends on your timeframe and TradingView plan, which means two timeframes can sometimes name a different closest day. That's not a bug, but it's a real inconsistency to be aware of. Matching doesn't start until after the day's first hour, so early-session signals aren't available. Early-close days squeeze the right-hand paths because the chart's time axis stops at the early close. And if volume bars cover the card, you'll need to bring the indicator to front via Visual order.

The bigger caveat: stocks, crypto and forex were not part of the author's testing. The script runs on them, but there are no numbers for those markets.

## Who it's for

Discretionary intraday traders who already have a directional view and want a sanity check on whether the remaining session can realistically reach their target. It suits futures traders most directly given the testing base, and anyone who thinks in terms of "have I seen this day before?" It is not for anyone looking for entries, signals, or a standalone system — the author says as much.

## Verdict

Ghost Days earns four stars for doing one narrow thing well and being candid about what it can't do. The normalisation logic is thoughtful, the volume weighting is a documented improvement over path alone, and the refusal to dress up direction as a signal is rare. It loses a star because the range edge is modest, the market coverage is thin, and the timeframe-dependent matching introduces a wrinkle you have to manage. Install it as a confluence tool, not an oracle, and it will do honest work.

⭐⭐⭐⭐

## Frequently Asked Questions

### Is Ghost Days [GBB] worth it?

That depends on your workflow — the sections above cover what it does and where it fits. Check the official TradingView page for the current feature set and author notes before you decide.

### Does this indicator repaint?

Check the author's own description on TradingView — repainting behaviour is script-specific and we won't assert it for you here.
## Go Deeper with The Indicator Lab

🔬 **The Lab Report** — 178 indicators. 20 markets. One consensus verdict every 15 minutes. Stop guessing which indicator to trust.

[Subscribe $149/mo →](https://theindicatorlab.com/the-lab-report/)

📈 **The Lab Edge** — Time-Series Momentum across 166 markets. The same framework institutions use. Weekly signals to your phone.

[Subscribe $249/mo →](https://theindicatorlab.com/lab-edge/)

📊 **Prefer to trade on your own?** Power your analysis on TradingView — the platform behind every review on this site.

[Try TradingView Free →](https://www.tradingview.com/?aff_id=166324)
*Affiliate link · We earn a commission at no extra cost to you*

---
*Data source: TradingView. This review is based on publicly available indicator information and the official TradingView script documentation. Always test indicators in a demo environment before live trading.*
