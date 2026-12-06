---
title: "Divergence Radar Axealgo Review — Momentum Indicator"
date: 2026-12-05T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/divergence-radar-axealgo.png"
tags:
  - "divergence radar axealgo"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Divergence Radar [AxeAlgo] review: a composite momentum oscillator with graded, order-flow and cross-market confirmed divergences. Honest verdict."
tv_script_url: "https://www.tradingview.com/script/TazBYGKm-Divergence-Radar-AxeAlgo/"
sources: ["https://www.tradingview.com/script/TazBYGKm-Divergence-Radar-AxeAlgo/"]
---
Divergence Radar is a momentum oscillator that refuses to sell you a signal. Its author ran the tests, found that divergences alone don't predict direction, and then built the tool around that finding instead of hiding it. That alone puts it ahead of most scripts in this category.

What you get is a composite momentum line built from RSI, Stochastic, CCI, MFI and MACD, all rescaled to 0–100 and averaged. Behind it sits an order-flow histogram showing net buying or selling per bar. Then comes the actual engine: a divergence scanner that checks up to seven oscillators at the same two swing points and hands each divergence a grade based on how much agreement and confirmation it can muster.

## What separates it from the usual divergence script

Most divergence tools draw a line between two oscillator peaks and call it a day. This one asks a harder question — how much evidence is behind this line?

Four things do the work:

**Oscillator agreement.** RSI, MACD histogram, Stochastic, CCI, MFI, OBV and an optional custom source are compared at the same pivots. You see the agreement as dots — ●●●●○○ tells you four of six agree. That's a far more honest presentation than a single line implying certainty.

**Order-flow confirmation.** Cumulative volume delta, built from lower-timeframe bars, is compared at the same two pivots. The logic is clean: price makes a lower low while net buying makes a higher low means selling is being absorbed.

**Cross-market confirmation (SMT).** A related market is checked at the same moments. Crypto pairs get BTC or ETH picked automatically, index futures get the NQ/ES/YM/RTY family, gold pairs with silver, EURUSD with GBPUSD. For everything else you choose the reference.

**Grades.** A, B and C, where A requires three or more oscillators agreeing plus every available confirmation. When confirmations aren't available — thin volume, no reference market — the grade falls back to oscillator count alone. Crucially, the author states plainly that grades count confirmations and are not win rates.

## The test results, stated up front

The script's description includes something you almost never see on TradingView: the author's own negative findings. Divergences on their own didn't predict direction. Win rates clustered around random-entry levels. More oscillators agreeing didn't help, and groups that looked good in an earlier period regressed later. Trend filters and RSI extremes didn't rescue it.

Only two additions improved results in both test periods: order flow and the cross-market check. Together, with a stop beyond the pivot and a 2R target, they moved a setup from clearly negative to roughly breakeven on hourly charts. They didn't help on 4-hour charts.

You can argue about methodology, but you can't accuse this script of marketing. It tells you its edge is thin and tells you where it lives.

## How to actually use it

The author's framing is the right one: context, not signals. A long you already planned from support carries more momentum evidence if a bullish divergence sits there with order flow backing it. A bearish divergence with order-flow confirmation against your position is a reason to tighten a stop or scale out — not to flip short.

The dashboard supports this workflow. A momentum gauge shows the current reading and direction, then the last bullish and bearish divergences with type, grade, oscillator count, bars ago, and whether each confirmation fired. Hovering a chart badge reveals the same detail.

Non-repainting behaviour is worth noting: a divergence is drawn only after its pivot confirms, which happens once the right-side bars close. It never moves afterward. The cost is a delay equal to the pivot's right bars — two by default.

## Pros and cons

**Pros**
- Transparent grading instead of a binary signal
- Order-flow and cross-market confirmations are genuinely uncommon in divergence tools
- The author documents that divergences don't predict direction — rare honesty
- Non-repainting, with the delay disclosed
- One pane replaces five oscillators if you want it to

**Cons**
- Divergences arrive a few bars after the swing by design — no way around it
- Order flow is estimated from lower-timeframe bar direction, not exchange trade data; older bars fall back to a bar-shape estimate
- Cross-market needs a closely related market and won't handle inverse pairs like EURUSD vs DXY
- Grades can look authoritative; they aren't probabilities
- The author's own tests found no positive edge after costs in any of twelve variants — you're buying a context tool, not an edge

## Who it's for

Discretionary traders who already have a plan and want a momentum second opinion. Swing traders on crypto, index futures, gold and major FX pairs — the markets where the automatic cross-market references work. Anyone who has been burned by divergence scripts that looked great in screenshots and failed live will appreciate the honesty here.

It is not for anyone looking for an entry trigger, and not for pure mechanical systems.

## FAQ

**Does it repaint?** No. Divergences are drawn after pivot confirmation and never moved or removed. The trade-off is the built-in delay.

**What do the grades mean?** They count how many oscillators agree and whether order flow and cross-market confirm. They are not win rates or probabilities.

**What happens on symbols without volume?** MFI, OBV and the order-flow check switch off automatically, and the grade adjusts.

**Can I use a single oscillator instead of the composite?** Yes — the pane can show RSI, MACD histogram, Stochastic, CCI or MFI on its own. Divergences are always checked against each oscillator separately regardless.

## Verdict

Four stars. The concept is well executed, the confirmations add real information, and the documentation is more honest than anything else in this niche. It loses a star because the author's own testing shows the underlying premise — divergence as a directional signal — doesn't hold up, and the tool can only grade the evidence, not create an edge from it. Install it as a context layer, not a strategy. ⭐⭐⭐⭐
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
