---
title: "High Volume Rejection Ds Zones Jpt Review — Volume Indicator"
date: 2026-12-08T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/high-volume-rejection-d-s-zones-jpt.png"
tags:
  - "high volume rejection d s zones jpt"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "High Volume Rejection D/S Zones [JPT] review: how it builds demand and supply zones from volume and wick rejection, its settings, pros, cons and limits."
tv_script_url: "https://www.tradingview.com/script/RDxYpzyQ-High-Volume-Rejection-D-S-Zones-JPT/"
sources: ["https://www.tradingview.com/script/RDxYpzyQ-High-Volume-Rejection-D-S-Zones-JPT/"]
---
Most supply-and-demand indicators are lazy. They drop a horizontal line where price turned once and call it a zone. This one asks a stricter question before it draws anything: was there unusual volume *and* a genuine rejection on that candle? That filter is the whole pitch, and it's a reasonable one.

## What it actually does

High Volume Rejection Demand & Supply Zones [JPT] is a study — not a signal generator — that paints rectangular zones on your chart. It combines three inputs the author documents: relative volume, candle structure, and wick rejection. When all three line up, you get a green demand zone or a red supply zone.

The mechanics are spelled out clearly:

- **Volume check.** Current candle volume is compared against its moving average, and a customizable multiplier decides what counts as "unusually high."
- **Bullish rejection (demand).** A significant lower wick, plus a close strong toward the top of the range, draws a green zone around the rejection candle's body and low.
- **Bearish rejection (supply).** A significant upper wick, plus a close strong toward the bottom of the range, draws a red zone around the candle's high and body.
- **Housekeeping.** Zones extend forward, get removed when price closes beyond their boundaries, and are capped in number to keep the chart readable.

That last part matters more than it sounds. Zone indicators that never clean up turn a chart into wallpaper within a week.

## The settings worth understanding

The author exposes the levers that actually change behaviour, which is the sign of a tool built by someone who has used it:

- **Volume Average Length** — the lookback for the volume baseline.
- **High Volume Multiplier** — how far above the average volume must sit to qualify.
- **Wick / Body Ratio** — the minimum rejection-wick size relative to the candle body.
- **Rejection Close Position** — how strongly the candle must close toward one end of its range.
- **Extend Zones**, **Show Zone Labels**, **Maximum Zones**, **Remove Invalidated Zones** — display and lifecycle controls.

No default values are published, so I won't pretend to know them. But the logic is transparent: tighten the multiplier and the wick ratio and you get fewer, higher-conviction zones; loosen them and you get more, noisier ones. Expect to spend a session tuning these to your instrument's typical volume profile.

## How you're meant to trade it

The author's own workflow is disciplined, and worth repeating because it's the correct way to use a zone tool:

1. Wait for a zone to form — don't chase it.
2. Let price come back to the zone. No retest, no trade.
3. Look for confirmation on the retest: a rejection candle, or a lower-timeframe structure shift.
4. Place your stop beyond the zone's invalidation boundary with a buffer, and target prior swing highs/lows, liquidity levels, or opposing zones.

Note that step 3 explicitly defers to price action. The indicator tells you *where* to pay attention, not *when* to pull the trigger. That's the right division of labour, and it's honest about it.

## Pros and cons

**Pros**

- The volume filter does real work. A wick rejection on thin volume is noise; requiring elevated relative volume removes a lot of it.
- Zones are drawn as areas, not lines — which is how supply and demand actually behave.
- Automatic invalidation and a zone cap keep the chart usable.
- The inputs map cleanly to the concept. Nothing feels bolted on.
- The documentation is unusually clear about what the tool does *not* prove.

**Cons**

- It's a study only. No alerts, entries, or targets are generated — you build the trade.
- Zone quality depends entirely on how you set the multiplier and wick ratio; there's no published starting point.
- It won't help trend traders looking for continuation signals. This is a reaction tool, and it's filed under "Trend" on TradingView more by category convention than by behaviour.
- Every finding still needs your own confirmation layer. The author says as much: high volume is not proof of institutional activity, and a rejection zone does not guarantee a reversal.

## Who it's for

Discretionary price-action traders who already trade supply and demand or order-block style zones and want a volume-qualified version of that workflow. It suits swing and intraday traders on liquid instruments where relative volume is meaningful. It is *not* for anyone wanting a plug-and-play signal, and it's a poor fit for very illiquid markets where volume comparisons are unreliable.

## FAQ

**Does it repaint?** Zones are drawn from completed rejection candles and extended forward; the author documents removal on invalidation, not redrawing of past zones. Treat the live, extending zone as provisional until price resolves it.

**Can I use it on any timeframe?** Nothing in the documentation restricts timeframe. Volume averaging behaves differently across timeframes, so the multiplier will need adjusting.

**Is high volume a sign of institutions?** No — the author states this directly. Volume is context, not proof.

## Verdict

This is a well-constructed, honestly documented zone tool. The volume filter is a genuine improvement over the line-drawing competition, the invalidation logic keeps charts clean, and the author resists overselling it. It loses a star because it's a component rather than a complete system — no alerts, no signals, and settings you have to calibrate yourself — but for a price-action trader who already knows how to work a retest, that's a fair trade.

**Rating: ⭐⭐⭐⭐ (4/5)**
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
