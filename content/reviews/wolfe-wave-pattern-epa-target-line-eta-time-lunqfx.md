---
title: "Wolfe Wave Pattern Epa Target Line Eta Time Lunqfx Review"
date: 2026-12-07T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/wolfe-wave-pattern-epa-target-line-eta-time-lunqfx.png"
tags:
  - "wolfe wave pattern epa target line eta time lunqfx"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Honest review of the LunqFX Wolfe Wave indicator for TradingView: EPA target line, ETA time projection, arrival window and a forward-tracking outcome panel."
tv_script_url: "https://www.tradingview.com/script/Nni4E1Rn-Wolfe-Wave-Pattern-EPA-Target-Line-ETA-Time-LunqFX/"
sources: ["https://www.tradingview.com/script/Nni4E1Rn-Wolfe-Wave-Pattern-EPA-Target-Line-ETA-Time-LunqFX/"]
---
Most Wolfe wave scripts stop at the drawing. You get the five points, the 1–4 line, and a chart littered with wedges that may or may not have gone anywhere. This one keeps score. That single design decision is what makes it worth a look.

## What it actually does

The indicator finds Wolfe wave patterns on confirmed swings and tracks each one forward until it either reaches its target or dies. It follows the classic Bill Wolfe structure: points 1 to 4 form a converging wedge, point 5 reaches or overshoots the 1–3 line, and the line through points 1 and 4 becomes the EPA — the estimated price at arrival. The apex of the wedge, where the 1–3 and 2–4 lines meet, gives the ETA.

Where it diverges from the usual fare is what happens after point 5. The script draws an arrival window ahead of price — a zone around the EPA at the ETA, a few bars either side — and then waits to see how the wave resolves. It records the outcome as EPA reached, reached late, failed, or expired. Those results accumulate into a per-symbol record in the panel.

## The panel is the selling point

A chart full of historical patterns tells you nothing if you don't know how they ended. The panel fixes that. While a wave runs, it shows the direction and stage, points 1 to 5 as chips lighting up as they confirm, a time ruler from point 5 to the ETA that fills bar by bar, bars left until the apex, where the 1–4 line sits on the current bar, and the state of the 2–4 line.

Between waves it doesn't go blank — it shows the last wave's result, how many bars it took, and how much of its time budget it used. And underneath all of that, always: the share of waves on this symbol that reached the EPA, the share that got there by the ETA bar, the share that broke the 2–4 line, and the average bars from point 5 to the EPA.

That is a genuinely useful feedback loop. You can look at a symbol and see whether the geometry has been resolving or fizzling before you commit to trading it.

## Reading the structure

The workflow is straightforward. Points 1 to 4 form first, and the 1–3 line marks where point 5 is expected. The script allows a small tolerance in ATR, so point 5 doesn't have to land exactly on the line — it can stop a little short.

Point 5 is a zone of interest, not a signal. The source is explicit about this: look for your own confirmation, and the classic one is a break of the 2–4 line, which the panel ticks when it happens. From there the EPA is your target and the ETA your timing. The arrival window shows both in advance.

The failure conditions are clean and worth knowing. If price makes a new swing on the side of point 4 before point 5 arrives, or point 5 doesn't show within the wait limit, the wedge is erased — it never became a Wolfe wave. After point 5, a close beyond point 5 marks the pattern failed. If neither the EPA nor a failure happens well past the ETA, it expires.

## Settings worth knowing about

The pattern inputs are all ATR-relative, which is sensible for something that needs to work across forex, gold, indices and crypto on 15m to 1D. You control direction (both, bullish only, bearish only), swing strength, minimum swing size, minimum wave 1–2, point 5 tolerance, and the max wait for point 5 expressed in multiples of the time from point 1 to point 3. Higher swing strength gives larger waves.

Drawing options let you extend the wedge lines to the apex, show the ETA time line, and show the arrival window. Patterns drawn defaults to 10 so past waves and their outcomes stay visible, while the record keeps all of them. There is also a neon candle mode and a glow effect, which is cosmetic and easy to switch off.

## Honest trade-offs

The non-repainting behaviour is a real plus. Everything is decided on closed bars from confirmed pivots, every point appears a few bars after the swing itself, and a wave with a confirmed point 5 is never redrawn. No `request.security`, no lookahead.

The cost of that integrity is lag. Swing confirmation delays every point by the swing strength number of bars, so point 5 is confirmed after the turn has already started. You are not getting in at the low; you are getting in after the script has enough evidence to call it.

The other structural limit: only one pattern is tracked at a time, and a new wedge isn't searched while one is running. On busy charts that can mean missing setups.

The ETA and arrival window are geometric projections, not forecasts. Price often reaches the EPA earlier, later, or not at all — the source says so plainly. And the record only covers the history loaded on your chart and only finished waves, so small samples are noisy. Check the wave count before trusting a percentage.

Finally, this is structure, a target line and a time projection. No entry, no stop loss, no position sizing. You bring the risk management.

## Who it's for

Discretionary swing and intraday traders who already read Wolfe waves and want the geometry plus a forward scoreboard. It suits people working forex, gold, indices or crypto on 15m to 1D who are comfortable waiting for confirmation. It is not for anyone looking for a signal-to-enter indicator, and not for scalpers who can't stomach swing-confirmation lag.

## FAQ

**Does it repaint?** No. Points are decided on closed bars from confirmed pivots, and a wave with a confirmed point 5 is never redrawn. Unconfirmed wedges that never get a point 5 are erased.

**Does it give entry signals?** No. It gives structure, an EPA target and an ETA time projection. The 2–4 break is flagged, but the entry decision is yours.

**Can I see how past patterns ended?** Yes — the panel shows the last wave's result between waves, and the record tallies EPA hit rate, on-time rate and average bars to the EPA for the symbol.

**What markets and timeframes?** Forex, gold, indices and crypto, 15m to 1D, per the source.

## Verdict

The forward-tracking is the reason to install this. Plenty of scripts can draw a Wolfe wave; very few tell you how the ones on your symbol actually resolved. The non-repainting discipline and the honest limitations — geometric projection, confirmation lag, one pattern at a time — make it a tool rather than a promise. It won't hand you entries, and you'll need your own confirmation and risk rules. If you already trade Wolfe waves and want a disciplined way to measure them, it earns its place.

Rating: ⭐⭐⭐⭐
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
