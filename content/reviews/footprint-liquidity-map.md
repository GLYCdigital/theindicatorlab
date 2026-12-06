---
title: "Footprint Liquidity Map Review — Market Structure Indicator"
date: 2026-12-07T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/footprint-liquidity-map.png"
tags:
  - "footprint liquidity map"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Honest review of Footprint Liquidity Map for TradingView: an estimated order-book heatmap built from footprint volume. Premium-only, with caveats."
tv_script_url: "https://www.tradingview.com/script/MagEmZTx-Footprint-Liquidity-Map/"
sources: ["https://www.tradingview.com/script/MagEmZTx-Footprint-Liquidity-Map/"]
---
Order book heatmaps are popular because they show resting limit orders before price arrives — something a candle chart simply can't do. Pine Script has no level 2 access, so a literal heatmap is impossible. The Footprint Liquidity Map, by EdgeTools, doesn't pretend otherwise. It starts from what `request.footprint()` actually provides — volume traded at each price inside a bar, split into buy and sell volume — and builds an *estimate* of where liquidity has recently been found. The assumptions are stated openly. That honesty is the reason this review exists at all.

## The core idea (and why it's defensible)

The script leans on established market microstructure research. The Kyle (1985) model treats market depth as the order flow needed to move price by one unit, so the price impact of a given volume falls as depth rises. In practice: a bar where a lot of volume traded but price barely moved points to liquidity that absorbed it. A bar that moved far on little volume met a thin book. The indicator inverts that relationship to estimate where resting liquidity has recently been.

That's a modelling choice, not a measurement. The script says so. It cannot see liquidity at prices where nothing traded, and it cannot see orders placed and cancelled. It is not a substitute for order book data.

## How the estimate is built

For every bar, the script computes an Amihud (2002)-style illiquidity measure: the absolute close-to-close move plus one tick, divided by the square root of the bar's footprint volume. On the first bar of an intraday session, only the open-to-close move counts — the overnight gap wasn't caused by that bar's volume. That impact is then compared with its own moving mean on a logarithmic scale, producing a weight capped between a quarter and four times. Each footprint row adds its volume times this weight to a per-price memory that decays with an adjustable half-life, 30 bars by default.

With the source switched to traded volume, the weight is fixed at one and the memory becomes plain footprint volume — useful as a comparison to see which levels owe their strength to absorption and which just to volume.

## What you actually see on the chart

The field behind price sums the memory into fifteen bands on a fixed price grid, shaded from the background toward the theme colour. Up to five level lines mark rows whose memory exceeds a multiple of the average row — twice the average by default. A line keeps its slot as long as it stays strong enough, so it becomes a continuous line over many bars. Colour runs on a logarithmic scale from blue (just above minimum) to red (fifteen times the average). Each line is drawn in three layers, producing the glow you'd recognise from heatmap platforms.

Bubbles sit at the footprint VWAP of each bar, sized by volume relative to its moving average, coloured green or red by the side with more volume. They're drawn for the visible range only, because the label budget allows at most 166 — when more bars are visible, neighbours get combined with summed volume, and zooming in splits them again. Tooltips give volume, ratio to average, delta and VWAP.

At the right edge, two columns summarise the current memory over the last 60 bars: a COB column (estimated liquidity per price) and an SVP column (traded volume per price, split into buy/sell share, with the highest row marked POC). Note that because both come from the decaying memory, this POC is the price with *most recent* volume, not a session POC.

## Pros and cons

**Pros**
- The methodology is documented and cited — you can audit the logic rather than take it on faith.
- The visual output is genuinely readable: shaded field, glowing levels, VWAP bubbles, and side columns together give a coherent picture.
- Two source modes (estimated liquidity vs. plain traded volume) let you separate absorption from raw activity.
- Five alerts, a dashboard with a professional view, and a watermark. Thorough packaging.
- Nine colour themes, including a Bookmap-style palette for people coming from that world.

**Cons**
- **Premium/Ultimate only.** Without `request.footprint()`, the map simply cannot be drawn. That's a hard gate.
- Footprint data is built from lower-timeframe bars, and buy/sell volume is assigned by intrabar direction — not aggressor side. Delta, bubble colour and SVP splits are approximations, and older bars are coarser than recent ones.
- Values can change when a bar recalculates, and history ends where TradingView stops supplying intrabars — the chart stays empty before that point.
- The script recalculates on every scroll and zoom, which can take noticeably longer with long histories or fine row settings.
- The field leaves a gap of about two bars wherever its grid moves to follow price.
- It does not work on Heikin Ashi, Renko and similar chart types.

## How to use it

Treat the levels and POC as *reference prices*, not signals. A bright level near price marks where large volume previously traded with little movement — a zone where one might expect a reaction, then check the following bars. The colour of a level says nothing about direction. The cleanest workflow is to pair the map with your own trend and context reading, and to switch between the two source modes to see whether a level's strength comes from absorption or just volume.

## Who it's for

Intraday discretionary traders on Premium or Ultimate plans who already think in terms of liquidity and want a structured visual proxy for it — not a signal machine. If you're on a lower tier, or you expect a true order book replica, this isn't for you.

## FAQ

**Does it show the real order book?** No. It estimates where liquidity has recently been found, using footprint volume and the price-impact relationship described above. It cannot see untraded prices or cancelled orders.

**Why is my chart empty in older history?** Footprint data depends on TradingView-supplied intrabars, which end at some point in the past. The script is honest about this rather than filling the gap.

**What does "POC" mean here?** The price row with the most recent volume in the decaying memory — not a session POC.

**Does it make performance claims?** No. The script explicitly states no backtest or return claim is made.

## Verdict

Four stars. The Footprint Liquidity Map is one of the more intellectually honest tools you'll find on TradingView — it takes a limited data source, states its assumptions, cites its references, and produces a genuinely useful visual. The Premium requirement, the approximation in delta and splits, and the recalculation overhead keep it from a fifth star. But if you trade intraday, have the plan, and want a liquidity-aware map without pretending it's something it isn't, this earns its place on your chart.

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
