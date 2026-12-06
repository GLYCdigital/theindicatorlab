---
title: "Parabolic SAR vs SuperTrend vs Chandelier Exit — Trailing Stop Showdown"
description: "Parabolic SAR, SuperTrend and Chandelier Exit all trail price, but they give back different amounts of a move. Here is which stop holds winners longest."
date: 2026-12-07
draft: false
type: blog
image: "/screenshots/chandelier-exit.png"
tags:
  - parabolic sar
  - supertrend
  - chandelier exit
  - trailing stops
  - comparison
author: "The Indicator Lab"
---

## The Question Nobody Asks

Every "best trailing stop indicator" article compares signal counts — who flipped first, who whipsawed less, which one looks cleaner on a screenshot. That's the wrong test.

You already know how to get into a trend. The expensive question is: **once you're right, how much of the move do you hand back before the stop takes you out?**

Parabolic SAR, SuperTrend and Chandelier Exit all trail price. They just charge you different rent for staying in the trade. Once you measure that rent in ATR units instead of points, the choice stops being a matter of taste.

---

## Three Stops, Three Different Anchors

| | Parabolic SAR | SuperTrend | Chandelier Exit |
|---|---|---|---|
| **Anchored to** | Price extreme + acceleration | Close ± ATR band | Highest high (or close) − ATR |
| **Trail distance** | Starts wide, tightens every bar | Fixed multiplier × ATR | Fixed multiplier × ATR |
| **Loosens when trend stalls?** | No — accelerates regardless | No — band locks | No — ratchets only |
| **Typical give-back** | Variable, shrinks into the move | ~Multiplier × ATR from the band | ~Multiplier × ATR from the extreme |
| **Fails by** | Tightening into noise | Slow flip on a hard reversal | Wide stop, late exit |

![Parabolic SAR on TradingView](/screenshots/parabolic-sar.png)

→ [Parabolic SAR review](/reviews/parabolic-sar/) — the AF settings that decide whether it trails or strangles

The structural difference matters more than the defaults. **Parabolic SAR** is the only one of the three whose stop distance *changes over time without price moving*. Its acceleration factor steps from 0.02 to a 0.20 cap, so the dot closes in on price every bar the trend continues — whether or not the trend is actually accelerating. That is a stop designed to exit a parabolic move, not a grinding one.

**SuperTrend** is the opposite: fixed ATR multiple, band only recalculates when price makes a new extreme. In a long trend the band sits at `close − (multiplier × ATR)` and ratchets up without ever loosening.

**Chandelier Exit** anchors to the highest high of the lookback (`highest high − 3 × ATR` by default), not to the current close. That single choice makes it the stickiest of the three — and the one that gives back the most when a trend ends.

![SuperTrend on TradingView](/screenshots/supertrend.png)

→ [SuperTrend review](/reviews/supertrend/) — why ATR(10) × 3 is the default and when to widen it

---

## The Give-Back Math

This is the part the comparison articles skip. Normalise the trail to ATR and the trade-off becomes obvious.

**Chandelier Exit gives back a fixed ~3 ATR from the swing high.** That is not a flaw, it's the price of admission. A 3 ATR stop survives normal pullbacks in a trending market. It also means a clean reversal costs you 3 ATR every time, and in a fast market that is most of the last leg.

**SuperTrend gives back up to its multiplier from the extreme close**, usually 2–3 ATR. Same story, but the band recalculates off the close rather than the high, so it trails a little closer on strong bars and a little further on weak ones. In practice it holds a trend marginally longer than Chandelier in choppy advances, and exits marginally later in a collapse.

**Parabolic SAR gives back almost nothing at the end — and that's the trap.** By the time a trend has run, the AF is at or near its cap and the dot is a fraction of an ATR from price. One ordinary pullback flips it. Traders read that as "SAR is fast." It isn't fast; it's just tight, and it got tight by tightening every bar regardless of what price did.

![Chandelier Exit on TradingView](/screenshots/chandelier-exit.png)

→ [Chandelier Exit review](/reviews/chandelier-exit/) — long/short variants and the lookback that changes everything

The practical ranking for *holding winners* is therefore: Chandelier and SuperTrend keep you in through noise at a known cost; Parabolic SAR keeps you in only while the move keeps accelerating.

---

## Where Each One Actually Belongs

- **Parabolic SAR** — momentum blow-offs and reversals you intend to scalp out of. Trail manually once the AF passes ~0.10; the built-in trail gets too tight to be useful on a swing.
- **SuperTrend** — the default swing trailing stop. One band, one flip, no maintenance. Widen the multiplier on higher-timeframe charts rather than shortening the ATR period.
- **Chandelier Exit** — wide, persistent trends: commodities, index futures, anything that trends in long legs and shakes out on shallow pullbacks. The 3 ATR give-back is the fee for not being shaken out early.

If you want a fourth option that removes the anchor question entirely, an [ATR Trailing Stop](/reviews/atr-trailing-stop/) trails off the close with a single multiplier — less clever than all three, and easier to size a position against.

![ATR Trailing Stop on TradingView](/screenshots/atr-trailing-stop.png)

One rule that matters more than the indicator choice: **never stack two trailing stops on the same position.** Whichever is tighter becomes the real exit, so you end up with Parabolic SAR's tightness and none of Chandelier's patience. Pick one, size the position to its give-back, and let it work.

---

## Bottom Line

Parabolic SAR, SuperTrend and Chandelier Exit all trail price, but they charge different rent: SAR tightens into the move and exits early, SuperTrend holds at a fixed ATR cost, Chandelier holds longest and pays the most at the end. Match the stop to the trend's character — accelerating moves to SAR, ordinary swings to SuperTrend, long grinding trends to Chandelier.

Already compared the first two? That's covered in our [SuperTrend vs Parabolic SAR breakdown](/blog/supertrend-vs-parabolic-sar-trend-following-showdown/). This one is about the third option most traders never test.

**Want the direction question answered for you?** The [Lab Report](/the-lab-report/) reads 178 indicators across 20 markets every 15 minutes and sends one consensus verdict to your phone, and [Lab Edge](/lab-edge/) adds weekly 166-market signal sets. 7-day free trial, cancel anytime.

---

*All indicators shown on live TradingView charts. Running these tools side by side needs a plan that supports multiple indicators per chart — [compare TradingView plans here](https://www.tradingview.com/?aff_id=166324).*
