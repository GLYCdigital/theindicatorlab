---
title: "Swing Excursion Trend Backquant Review — Momentum Indicator"
date: 2026-12-05T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/swing-excursion-trend-backquant.png"
tags:
  - "swing excursion trend backquant"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Swing Excursion Trend [BackQuant] review: a trailing trend indicator that sizes its rails from historical confirmed swing percentiles. Honest 4-star verdict."
tv_script_url: "https://www.tradingview.com/script/wdVpZsnA-Swing-Excursion-Trend-BackQuant/"
sources: ["https://www.tradingview.com/script/wdVpZsnA-Swing-Excursion-Trend-BackQuant/"]
---
Most trailing trend tools pick their width from a fixed input — an ATR multiple, a percentage, something you tune by hand. Swing Excursion Trend [BackQuant] takes a different route: it measures how big confirmed price swings have actually been, then sizes its trail from that history. That single design decision is what separates it from the pile of supertrend-style clones.

## What it actually does

The indicator identifies confirmed pivot highs and lows using TradingView's pivot functions, with a Swing Strength input controlling how many bars on each side are required. It then measures the percentage move between alternating pivots and stores two separate histories: downside swings (pivot high to pivot low) and upside swings (pivot low to pivot high).

A selected percentile of each history becomes the trail width. The bullish trail uses the downside swing percentile, the bearish trail uses the upside percentile. That asymmetry matters — if downside and upside moves have behaved differently in the sample, the two rails will be different widths. The active trail ratchets from a high or low watermark and only flips when Close moves beyond the rail by a configurable Reversal Buffer.

## Where the design earns its keep

The persistent-width behaviour is the most interesting part. When the percentile rises, the stored width expands immediately. When it falls, it contracts gradually according to Width Tightening Speed. A value of 1 applies downward changes instantly. In practice this means the trail widens fast when volatility picks up but doesn't snap tight the moment things calm down — a sensible asymmetry that avoids whipsaw-tightening.

The confirmed-pivot requirement is another honest choice. Because a pivot is only available after the bars to its right complete, the stored history is built from finished swings, not half-formed ones. The script also keeps the more extreme level when multiple same-direction pivots appear before an opposite one, so the sample isn't polluted by minor noise.

One point the documentation is refreshingly clear about: the percentile is an empirical measurement of stored swings, **not** a probability that price stays inside the trail. That distinction gets blurred in a lot of indicator marketing. Here it's stated plainly.

## How you'd work with it

Set Swing Strength first — higher values find broader swings but take longer to confirm. Stored Swings caps how many completed excursions are retained per direction, and Minimum Samples prevents the system from activating until both sides have enough data. That last guard is important; a percentile built on two swings is not a percentile you want sizing your rail.

From there, Excursion Percentile picks the point in the distribution (the 80th, for example, uses a relatively large historical swing rather than the average), Multiplier scales it, and Reversal Buffer adds distance beyond the rail before a flip is accepted. The Data Window exposes raw and persistent excursion percentages, both widths, both watermarks, and sample counts — useful if you want to see whether the width is being driven by real history or a thin sample.

## Pros and cons

**Pros**
- Trail width is derived from measured swing behaviour rather than a hand-tuned constant.
- Separate upside/downside histories allow genuinely asymmetric rails.
- Immediate widening, gradual tightening is a defensible volatility response.
- Clear documentation of what the percentile does and does not mean.
- Three alert types covering both flips and the combined transition.

**Cons**
- Everything lags by the Swing Strength confirmation window — pivots aren't known until the right-side bars complete.
- Small sample counts produce less stable percentile estimates, and the docs say so.
- Reversals are judged on Close even though samples come from pivot highs and lows — a small inconsistency in logic.
- Changing Swing Strength redefines which moves qualify, so the character of the trail shifts with it.

## Who it suits

Discretionary trend traders who want a trailing stop that respects actual swing structure rather than a fixed volatility multiple. It's also a reasonable fit for anyone building a systematic exit rule who wants the width to adapt on its own. Scalpers and anyone needing instant reversal signals will find the confirmation lag frustrating.

## FAQ

**Does a higher percentile mean a safer trail?**
No. It means the trail uses a larger historical swing sample, making it wider. The docs explicitly note percentile values are not reversal probabilities.

**Why do the bull and bear rails differ in width?**
Because they pull from separate histories — downside swings size the bullish trail, upside swings size the bearish one. If those distributions differ, so do the rails.

**What does Break Trail On Flips do?**
It hides the trail on the exact flip bar to avoid drawing a connecting line between the old and new trails. Visualization only.

**Can I see the underlying numbers?**
Yes — the Data Window exposes raw and persistent excursion percentages, both widths, both watermarks, and sample counts.

## Verdict

The core idea — sizing a trailing rail from the empirical distribution of confirmed swings, with asymmetric bull/bear widths and a widening-fast/tightening-slow persistence rule — is genuinely differentiated and well documented. The lag from pivot confirmation and the Close-vs-pivot reversal inconsistency keep it short of five stars, but as a swing-aware trailing trend system it's a well-reasoned piece of work.

**Rating: ⭐⭐⭐⭐ (4/5)**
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
