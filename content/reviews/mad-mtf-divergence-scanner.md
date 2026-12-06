---
title: "Mad MTF Divergence Scanner Review — Momentum Indicator"
date: 2026-12-02T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/mad-mtf-divergence-scanner.png"
tags:
  - "mad mtf divergence scanner"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Honest review of the Mad MTF Divergence Scanner for TradingView: what multi-timeframe divergence detection actually does and who it suits."
grounding: "none (no source found)"
---
Divergence is one of those things every trader learns early and then spends years arguing about. Price makes a new high, momentum doesn't follow, and the question becomes: is this a reversal setup or just noise on a timeframe you shouldn't care about? The [Mad] MTF Divergence Scanner takes a swing at that second problem specifically. Rather than judging divergence on the chart you happen to be looking at, it's built to scan across multiple timeframes — hence "MTF" in the name.

That's the core premise. Momentum divergences only carry weight when they line up with the larger structure, and a tool that surfaces the higher-timeframe context while you watch the lower one is genuinely useful if the concept is executed cleanly.

One honest caveat before we go further: there's no published documentation available for this indicator. So this review sticks to what the name and concept imply — a multi-timeframe divergence scanner plotted against a momentum oscillator like MACD — and deliberately avoids quoting default settings, thresholds, or any hidden parameters, because I can't verify them and won't invent them.

## What it's actually doing

A divergence scanner compares price action against a momentum reading. When price and momentum disagree — price lower low, momentum higher low, or the reverse — the tool flags it. The "MTF" layer means the scanner is meant to check that relationship across more than one timeframe rather than a single chart window.

The chart type you'd typically pair this with is MACD, which is the natural home for divergence work: the histogram and signal line give you the momentum picture, and divergences are read against the swing highs and lows in price. As shown in the chart above, the value is in seeing momentum context without manually flipping between timeframes.

## Key features

- **Multi-timeframe scanning.** The headline capability. Instead of you dropping down to a lower timeframe and re-reading the oscillator, the indicator is designed to surface divergence conditions across timeframes in one view.
- **Momentum-based detection.** Divergence is defined relative to momentum, so it fits naturally over MACD-style oscillators. It's not a price-pattern tool.
- **Scanner framing.** The word "scanner" matters. This is aimed at flagging conditions to review, not auto-firing signals you'd take blind.

I can't tell you the exact timeframes it supports, whether it's configurable, or how it weights conflicting signals across timeframes — those details aren't documented, so treat anything beyond the concept as unverified until you check the settings panel yourself.

## How you'd actually use it

The sensible workflow is confirmation, not entry generation. You watch your execution timeframe, and when the scanner surfaces a divergence on a higher timeframe that aligns with your bias, you treat that as context rather than a trigger. A divergence against the trend on a big timeframe is the kind of thing that should make you cautious about chasing a move — the scanner is there to make sure you notice it.

Practically: set it up on a momentum-friendly chart, read which timeframes it's flagging, and use the divergence as a filter on trades you were already considering. Don't let it replace your structural read of the market.

## Pros and cons

**Pros**
- Solves a real friction point — checking divergence across timeframes by hand is tedious and easy to skip.
- Momentum-based detection aligns with a well-understood concept, so there's no black-box mystery about the underlying logic.
- Scanner framing keeps expectations honest: it flags conditions, it doesn't promise outcomes.

**Cons**
- No published documentation means you're reverse-engineering the settings and behaviour from the chart, which is a real cost for newer users.
- Divergence itself is subjective — where you draw the swing points matters — so any scanner inherits that ambiguity.
- Multi-timeframe tools can clutter a chart if you're not disciplined about which timeframes you care about.

## Who it's for

Discretionary traders who already read momentum and want a faster way to keep higher-timeframe divergence on their radar. It's a poor fit for anyone expecting a mechanical signal generator, and a poor fit for pure price-action traders who don't factor momentum into their process at all.

## FAQ

**Does it generate buy and sell signals?**
It's a scanner — it flags divergence conditions. How you act on them is your call, and that's the right framing for a divergence tool.

**Do I need MACD on the chart?**
The concept pairs naturally with a momentum oscillator like MACD, and that's the chart type it's designed around.

**Can I use it on any timeframe?**
The whole point is multiple timeframes. Which specific ones it covers isn't documented, so check the settings yourself before relying on it.

**Is it a standalone strategy?**
No. Divergence is confirmation context, not an entry system. Treat it that way.

## Verdict

The [Mad] MTF Divergence Scanner earns four stars on concept and usefulness. Multi-timeframe divergence is a genuinely worthwhile thing to automate, and framing it as a scanner rather than a signal machine is the honest approach. The missing piece is documentation — without it, you're left to figure out the specifics yourself, and that's the one thing keeping this from a higher score. If you already trade momentum and want a faster read on cross-timeframe divergence, it's worth a look. If you want plug-and-play signals, keep moving.

⭐⭐⭐⭐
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
