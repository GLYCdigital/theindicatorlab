---
title: "Level Radar Gbb Review — Trend Indicator"
date: 2026-12-06T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/level-radar-gbb.png"
tags:
  - "level radar gbb"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Level Radar [GBB] puts a touch-probability on key session levels (PDH, PDL, PDC, ORH, ORL) and self-checks those odds with an on-chart scoreboard."
tv_script_url: "https://www.tradingview.com/script/AmwVr0kF-Level-Radar-GBB/"
sources: ["https://www.tradingview.com/script/AmwVr0kF-Level-Radar-GBB/"]
---
Most level indicators just draw the lines. PDH, PDL, previous close, opening range — you know they matter, but the chart gives you no sense of whether price is likely to actually reach them before the day ends. Level Radar [GBB] tries to answer that one question, and then — this is the unusual part — it keeps score of whether its own answers were any good.

## What it actually does

For each named level on your chart, the indicator shows a probability that price touches it before the session closes. Those odds are attached to the line label alongside the level name and price, and the brightness of the line scales with how likely a touch is. A tick mark means the level was already touched that day, so the odds then represent the chance of another touch.

The levels covered are the ones most intraday traders already watch: previous day's high, low and close (PDH/PDL/PDC), overnight high and low (ONH/ONL), the session open, opening range high and low (ORH/ORL), and today's running high and low. For HOD and LOD, the odds flip meaning — they're the chance of a new high or new low before the close.

There's also a panel that ranks every level by odds with a ten-step meter, tells you the next likely touch and how far away it is, shows a session clock and a range comparison like "range 1.30×" against the usual session range. Between sessions it lists the next session's levels as far as they're known, with no odds until the open.

## How the odds are built

This is where the indicator earns its keep. Three inputs drive the numbers: distance to the level, time left in the session, and how much the market typically moves.

The scale comes from the average range of the last 10 completed sessions, with the remaining move growing with the square root of time left. On session charts there's an adjustment for how today's range compares to the usual range by that time of day, bounded between 0.5× and 2× — a quiet morning lowers the odds, a busy one raises them. On full-day charts the time left is weighted by a time-of-day volatility profile built from the last 60 sessions, so a dead overnight hour counts for less than the US open.

Distance gets converted to probability through one of two curves. Session charts (stocks, US equity index futures, custom sessions) use a long-run empirical curve built from ES, NQ, YM and GC 5-minute bars spanning 2011 to 2026, recording how far price travelled in the rest of the session at 16 time steps. Full-day charts use the random-walk touch law. Your own chart's last 20 sessions are then mixed in with a weight of n / (n + 80), so early on the long-run curve dominates and the symbol's own behaviour takes over as history accumulates.

## The scoreboard is the honest bit

A probability nobody checks is just decoration. For each named level, the scoreboard records one forecast per session — taken at the open, or at the end of the opening range for ORH/ORL — then checks at session close whether the level was touched after that point. It compares the average forecast against the share of levels actually touched. Compact mode shows the total; Full mode breaks it down per level with the gap in percentage points, where positive means levels were touched more often than forecast.

That's a calibration check, and it's rare to see one built in. If the forecasts and the realised touch rate stay close over many sessions, the odds are behaving on that chart. If they drift, you'll see it.

## Practical use

Treat it as a prioritisation tool for the levels you already watch. The ranked panel and the next-likely-touch line tell you which level deserves attention right now and roughly how far away it is. The touched checkmark tells you a level is spent — and the odds then refer to a re-touch, which changes how you read it. Alerts fire on bar close for a level touch or for odds rising above a threshold (65% default), and you set one alert with "Any alert() function call".

## Pros and cons

**Pros**
- Probabilities are attached to the levels traders already use, not some abstract signal.
- The scoreboard is a genuine calibration check — it will tell you when the odds aren't holding up.
- Transparent methodology with a Data Window listing every level, its odds and the scoreboard counts.
- Sensible handling of time-of-day volatility on full-day charts.

**Cons**
- Needs history: odds don't appear until 3 completed sessions, the chart's own table fills over 20, and the time-of-day profile over 60. Early readings lean heavily on the long-run curve.
- Session length is taken as the most common of the last 5 sessions, so early-close days get treated as normal length — the clock and odds will be off.
- ONH/ONL need extended-hours data and a session that doesn't cover the full day.
- The odds say nothing about direction or what happens after the touch. They're a touch probability, not a trade signal.
- Intraday charts only (1 to 60 minutes).

## Who it's for

Intraday traders who already mark previous-day and opening-range levels and want a quantitative sense of which ones matter today. It's especially useful for anyone who tracks their own hit rate on level plays and wants a built-in reality check. Swing traders and anyone on daily charts should look elsewhere.

## FAQ

**Does it repaint?** Levels from past bars don't. On the live bar the odds update with every tick, but touches and alerts confirm on bar close.

**What if it says "Warming up"?** You have fewer than 3 completed sessions. Wait for history to accumulate.

**Can I use a custom session?** Yes — Session setting takes Auto, Full day or Custom, and Custom accepts your own session and time zone.

**Does it predict direction?** No. It's a touch probability only, and the script's own disclaimer says so.

## Verdict

Level Radar [GBB] does something most level indicators don't: it quantifies and then audits itself. The methodology is documented, the scoreboard is a real calibration tool, and the odds are tied to levels you already trade. The warm-up period and the early-close edge case keep it off five stars, and the odds are a touch probability — not a directional signal, so don't read them as one. For intraday traders who live on session levels, it's a genuinely useful addition.

⭐⭐⭐⭐ (4/5)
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
