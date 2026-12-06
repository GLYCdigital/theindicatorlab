---
title: "HTF Pivot Sweeps Afd Review — Market Structure Indicator"
date: 2026-12-07T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/htf-pivot-sweeps-afd.png"
tags:
  - "htf pivot sweeps afd"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "HTF Pivot Sweeps [AFD] review: tracks up to three higher-timeframe pivot levels, flags trap and reclaim sweeps, and grades signals 0–100. Honest look."
tv_script_url: "https://www.tradingview.com/script/hHWo74cM-HTF-Pivot-Sweeps-AFD/"
sources: ["https://www.tradingview.com/script/hHWo74cM-HTF-Pivot-Sweeps-AFD/"]
---
Most pivot indicators dump every level onto your chart and leave you to sort out which ones still matter. HTF Pivot Sweeps [AFD] takes the opposite approach: it draws only the nearest *untouched* higher-timeframe pivots, and it tells you when price sweeps one and closes back inside. That's a narrow job, done deliberately.

## What it actually does

The script tracks up to three higher timeframes on one chart. You can let it pick them automatically from a fixed ladder based on your chart timeframe — the source gives the example of 1H and 4H appearing on a 15m chart — or set explicit presets (15m, 1H, 4H, 1D, 1W, 1M). Each slot gets its own pivot model: Swing (L/R), Floor Pivots, Fibonacci, Camarilla, Woodie, Classic, or DM. Floor Pivots and Classic share a formula, and the source notes the model slots project different level sets — formula slots project R1/R2 & S1/S2, Camarilla H3/H4 & L3/L4, DM R1 & S1. There's no CPR or PDH/PDL.

The filtering is the point. A level that price has already traded through when it first appears isn't drawn, and only exact duplicates within one tick merge. So what you see are genuinely fresh HTF levels — the ones a sweep would actually mean something against.

## Triggers and the plan logic

Two sweep types fire on confirmed bars. A **Trap** is a one-bar event: the wick pierces an untouched HTF pivot by at least 0.05 ATR and the confirmed close finishes back inside. A **Trap + Reclaim** is the multi-bar version — price closes up to 1.00 ATR beyond the level, then closes back inside within a configurable bar window.

When a signal fires, the script projects a frozen plan. Entry is the signal bar close. The stop sits beyond the sweep extreme and the swept level plus a 0.25 × 14-bar ATR buffer, with a 0.50 ATR minimum risk and no plan drawn above 3.5 ATR. T1–T3 come from the next untouched opposite-side HTF levels beyond entry, nearest first, at least 0.25 ATR apart — and only from the timeframes you select in Target HTFs (default: the swept HTF and higher). Fewer targets when fewer exist, no plan when none exist.

That last detail matters. The script doesn't fake targets. If there's nothing structural to aim at, it tells you why in the Full alert and in the status table until the next bar closes.

## The grade

Every signal gets a 0–100 grade, frozen at bar close, built from four components:

- **HTF Tier (0–30):** base score by the highest swept timeframe — 15m scores 12, up to 30 for 1W/1M.
- **Pivot Departure / Prior Range (0–25):** how far price pushed away before confirmation (in HTF ATRs for swing pivots; prior HTF bar range vs HTF ATR for formula models), full score at 3 HTF ATR.
- **Rejection & Reclaim (0–25):** wick ratio plus close distance back inside.
- **Relative Volume (0–20):** sweep volume vs a 20-bar SMA, full score at 2× average. Missing volume gets a neutral 10/20 and a "Vol: n/a" disclosure.

Tiers are Strong (75–100), Standard (50–74), Weak (0–49), filterable across markers, plans, alerts, and the Screener. The source is careful to call this a description of the signal bar, not a forecast — and that's the right framing.

## Pros and cons

**Pros**
- The untouched-level filter is genuinely useful. Fewer lines, less noise, and the levels you see are the ones that haven't been spent.
- Per-timeframe model selection is unusual. You can run a swing model on one HTF and Camarilla on another without opening three charts.
- The plan logic is honest about its limits — ATR-bounded stops, minimum target spacing, explicit "no plan" messaging.
- The grade is fully disclosed. No black box; you can see every component and its weight.
- Native Pine Screener columns and structured alert payloads (Full, JSON, Brief) make it scriptable.

**Cons**
- The confirmed-bar discipline is correct but slow. You won't get a signal until the bar closes, which rules out scalping the wick in real time.
- Standard time-based bars are required. Heikin Ashi, Renko, Kagi, Line Break, Point & Figure, Range, and tick charts fail closed with zero drawings.
- Charts at or above 1M draw no HTF pivots at all.
- The Screener runs on shorter history than the chart (the source cites 500 bars in a 15m test), so its columns can disagree with what you see on the chart — plan columns included.
- Two-sided sweep bars emit nothing and report "Ambiguous bar." Defensible, but you lose the signal.

## How to use it

Treat it as a confluence layer, not a signal generator. Set your HTF slots to the timeframes above your trading timeframe, pick pivot models that match your style, and let the untouched levels sit quietly on the chart. When a Trap or Reclaim fires, check the grade tier before acting — a Weak signal at a 15m pivot is a very different proposition from a Strong signal at a daily one. The frozen plan gives you a structural stop and level-based targets, so the risk is defined before you enter.

The status table is the underrated piece. Nearest HTF High/Low with distance in pips, points, or currency, plus Stop and T1–T3 with hit state, means you can read the setup without hovering over lines.

## Who it's for

Discretionary intraday and swing traders who already think in terms of liquidity sweeps and want HTF structure without chart clutter. Pine developers will appreciate the Screener outputs and JSON alerts. It's less suited to pure mechanical traders who want a buy/sell arrow with no interpretation, and useless to anyone trading non-standard chart types.

## FAQ

**Does it repaint?** Admissions, triggers, retirements, plans, grades, and most alerts evaluate on confirmed closes. The source does note that on the forming bar, nearest-level tagging and status-table distances follow live price, and touched marks update until the bar closes.

**Can I use it on Heikin Ashi?** No — it fails closed on non-standard bars.

**Is the grade a win-rate estimate?** No. It describes the signal bar and its sweep geometry, not future outcomes.

## Verdict

HTF Pivot Sweeps [AFD] is a focused, well-documented tool that solves a real annoyance: keeping higher-timeframe pivots visible without drowning the chart. The untouched-only filter and per-timeframe model selection are the standout features, and the disclosed grading system is refreshingly transparent. The confirmed-bar lag and chart-type restrictions are real trade-offs, and the Screener's shorter history is a caveat worth knowing. But if your process revolves around sweeps of significant HTF levels, this is a solid addition.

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
