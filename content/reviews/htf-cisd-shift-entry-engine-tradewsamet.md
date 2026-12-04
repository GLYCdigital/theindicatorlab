---
title: "HTF Cisd Shift Entry Engine Tradewsamet Review — Trend"
date: 2026-12-05T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/htf-cisd-shift-entry-engine-tradewsamet.png"
tags:
  - "htf cisd shift entry engine tradewsamet"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "A disciplined CISD entry engine that demands a level sweep, a delivery shift and a retest. Honest review of its logic, exit models and limits."
tv_script_url: "https://www.tradingview.com/script/rYESnhob-HTF-CISD-Shift-Entry-Engine-tradewsamet/"
sources: ["https://www.tradingview.com/script/rYESnhob-HTF-CISD-Shift-Entry-Engine-tradewsamet/"]
---
Most "Change in State of Delivery" scripts paint every candle that closes through the open of an opposite run. On an intraday chart that's a dozen signals before lunch, half of them in the middle of a range. This one takes a stricter line: a shift only matters if a level was taken first. That single constraint is the whole pitch, and everything else in the script hangs off it.

## What it actually does

The engine tracks untaken highs and lows from several sources — higher-timeframe and mid-timeframe swings, completed session extremes, and the previous day and previous week. When price trades through one of those levels, the script measures the candle run that delivered price into the sweep. A close back through the open of that run, with a body of at least the Displacement setting (default 0.5 ATR), confirms the CISD. That arms an entry zone with a defined entry, invalidation and exit plan, and the zone waits to be retested.

The order matters: level, then shift, then entry. A shift with no level behind it is ignored. That's the filter most CISD tools lack, and it's the reason this one is worth a look.

## Where it differs from the crowd

A few design choices stand out from the documentation.

**The CISD level is measured, not guessed.** It's the open of the entire same-direction run that produced the swept extreme — up to 12 candles — not just the last opposite candle. That changes where the zone sits.

**Acceptance kills the idea.** If price closes more than 1.5 ATR beyond the taken level before the shift appears, the watch is dropped. The move is treated as real acceptance rather than a sweep to fade.

**Levels are deduplicated.** Levels within 0.1 ATR of each other count as one, and when several are taken in the same move the script measures from the deepest and names it on the chart, e.g. PDL+4H LOW.

**Four exit models share one entry.** Runner, Target + Runner, Final Target and Scale Out 1·2·3 all use the same entries and the same 1R, so you can switch models and watch the history recalculate. That's a genuinely useful comparison tool.

## How you'd use it

The documented workflow starts on a 15-minute chart, which auto-pairs with 4H levels. The panel shows a large state — SCANNING, LONG or SHORT — with three numbered steps beneath it: level taken, shift, entry on retest. Each step checks off as it completes and shows how long ago that happened.

While a zone is armed, the panel shows the remaining retest window and the distance to entry in ATR. Once in a setup, the plan section lists the entry, the current invalidation and where the trail reaches the entry. The chart labels the swept extreme with ①, the CISD with ②, and draws the red area between entry and invalidation, turning green as the trail locks in.

The panel's history reports net R with costs, the number of setups and the last 14 outcomes. Worth reading as a description of the loaded bars, not a forecast — the documentation says so itself.

## Pros and cons

**Pros**
- The level-first filter is the right idea for CISD, and few tools implement it.
- Non-repainting, confirmed on bar close, built from the chart's own bars with no external timeframe requests.
- History charges costs (0.5% of daily ATR for spread and slippage) and assumes the less favourable intra-bar order. That's more honest than most.
- Four exit models on identical entries make comparison easy.
- The chart drawing is carefully thought through — trail steps, locked-in area, plan path all separate from actual result.

**Cons**
- The documentation is candid that with the Runner model most setups end at invalidation, and the history depends on a small number of long runs. Long losing streaks are normal. That's a real psychological hurdle.
- Defaults were chosen on gold at 15 minutes. Other symbols and timeframes need checking before you trust them.
- The trend filter and trail need directional markets; ranges produce more invalidations.
- Overnight financing isn't in the cost model, and runners can stay open for days.
- It's a lot of moving parts. If you want a one-line signal, this isn't it.

## Who it's for

Discretionary intraday traders who already think in terms of liquidity sweeps and delivery shifts, and who want a structured entry-and-invalidation framework rather than a signal generator. It suits people who can sit through invalidated setups without abandoning the model. Less suited to scalpers wanting frequent triggers, or anyone who treats panel history as a performance guarantee.

## FAQ

**Does it repaint?** No — every state change is confirmed on bar close, per the documentation.

**Which exit model should I start with?** The source calls Target + Runner the more balanced choice, noting Runner often ends at invalidation.

**Does it work on any symbol?** It runs on any standard-candle chart, but defaults were set on XAUUSD 15m and should be re-checked elsewhere. Non-standard chart types trigger a warning.

**Does the history include costs?** Yes, spread and slippage are estimated; overnight financing is not.

## Verdict

This is a disciplined, well-constructed take on CISD that fixes the main weakness of the genre — signal spam — by demanding a level sweep first. The exit models, cost-aware history and careful chart drawing show real thought. It loses a star because the Runner model's invalidation-heavy nature and the gold-specific defaults mean it needs work before it fits your market, and the panel history shouldn't be read as a promise.

⭐⭐⭐⭐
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
