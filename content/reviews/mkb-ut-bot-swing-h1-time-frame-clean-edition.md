---
title: "Mkb Ut Bot Swing H1 Time Frame Clean Edition Review — Trend"
date: 2026-12-05T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/mkb-ut-bot-swing-h1-time-frame-clean-edition.png"
tags:
  - "mkb ut bot swing h1 time frame clean edition"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Honest review of MKB UT Bot Swing Pro H1 Clean Edition: an ATR-based H1 trend system with H4 confirmation, smart filters and dynamic stops."
tv_script_url: "https://www.tradingview.com/script/ZYzZA1jE-MKB-UT-Bot-Swing-Pro-H1-Time-frame-Clean-Edition/"
sources: ["https://www.tradingview.com/script/ZYzZA1jE-MKB-UT-Bot-Swing-Pro-H1-Time-frame-Clean-Edition/"]
---
Most UT Bot scripts on TradingView are one thing: an ATR trailing stop that flips color. The MKB UT Bot Swing Pro – Clean Edition is a different animal. It's a full trend-following system built specifically around the 1-hour timeframe, and it wraps the UT Bot ATR concept in higher-timeframe confirmation, a consolidation filter, pullback re-entries and dynamic risk management.

The question is whether all that scaffolding makes it a better tool or just a busier one. Here's the honest breakdown.

## What it actually does

At its core is the UT Bot ATR trailing stop — the same mechanic you'll recognise from countless scripts. What MKB adds is a stack of filters on top. The H1 UT Bot generates the directional signal, and the H4 trend acts as a confirmation gate. If H4 is bullish, you're looking for qualified H1 buys; if bearish, qualified H1 sells. When the two disagree, the tool tells you to wait. An optional Daily confirmation layer can be switched on for a more selective posture.

On top of that sits a "Smart Market Filter" that uses ADX, CHOP and UT Bot signal frequency to detect consolidation. That's a genuinely sensible combination — trend strength, chop detection and raw signal density all measure "is this market actually trending" from different angles.

## The signal vocabulary

The indicator doesn't just print BUY and SELL. There are four entry types plus a WAIT state:

- **BUY / SELL** — qualified reversals or continuations aligned with the trend and filters
- **RB (Rebuy) / RS (Resell)** — pullback recovery signals within an established trend, only when no position is active
- **WAIT** — conditions, alignment or stop distance aren't suitable

The RB/RS distinction matters. It's the difference between chasing a new trend and re-entering one you already believe in — a real swing-trading problem that most UT Bot variants ignore entirely.

## Candle colors and the trade state

This is where the "Clean Edition" earns its name. Candle colors track the *active trade state*, not candle direction. Green means an active long, red means an active short, grey means flat. A temporarily red candle inside a green BUY position doesn't invalidate anything — and that's the point. It's a visual reminder to stop micromanaging H1 positions on lower-timeframe noise.

The compact dashboard shows the H1, H4 and Daily trends, the active stop, and the trade state. It's the kind of at-a-glance panel that saves you flipping between timeframes.

## Risk management — the strongest part

The default stop method is "Hybrid," which combines ATR volatility, UT Bot levels and confirmed market structure. There's no fixed take-profit; the design philosophy is to let winners run and trail the stop instead.

Profit protection is tiered and explicit in the documentation:
- Break-even at 1R
- Trailing stop activation at 1.5R
- Locking 1R of profit once 2R is reached, when price permits

There's also an adjustable stop-distance limit to avoid absurdly wide initial stops. That last detail is a small thing that shows the author actually thought about position sizing rather than just drawing a line.

## Defaults worth knowing

The recommended configuration is H1 chart, H1 Key Value 3, ATR 14, H4 Key 3, ATR 14, H4 confirmation ON, Daily OFF, Balanced filter, continuation and re-entry ON with a maximum of two re-entries. The documentation explains the Key Value sensitivity ladder honestly — Key 2 is noisier, Key 3 is the balanced starting point, and Key 4–5 are progressively more selective at the cost of slower reversals. That's more transparency than most script authors offer.

## Pros and cons

**Pros**
- Genuinely systematic: trend confirmation, filtering, entries, exits and stops all in one coherent framework
- The RB/RS pullback logic addresses a real gap in standard UT Bot scripts
- Documented, tiered profit protection instead of a vague trailing line
- Clean visuals and a dashboard that respects the H1 swing horizon
- Granular alert conditions — including separate exit-long, exit-short, stop-hit and trailing-update alerts — which makes it automatable

**Cons**
- It's built and tuned around H1. Using it elsewhere means rethinking the whole configuration, and the author says as much
- The stack of filters (H4, optional Daily, five filter modes, continuation, re-entry) creates a lot of knobs. More settings means more ways to curve-fit your own decisions
- No fixed take-profit will frustrate traders who want a defined target rather than a trailing exit
- The "Clean Edition" label implies a fuller version exists, though the source doesn't expand on the difference

## Who it's for

Swing traders working the 1-hour chart who already understand ATR-based stops and want a structured system rather than a single line. It suits someone who trades gold, FX majors, crypto or indices on H1 and is disciplined enough to hold through intrabar noise. It is not for scalpers, and not for anyone who wants a one-setting indicator they can drop on any timeframe.

## FAQ

**Does it repaint?** The documentation states signals are confirmed on candle close. Alerts should be set to "Once Per Bar Close" to match.

**Can I use it on a 15-minute chart?** The source doesn't forbid it, but every default is built around H1. You'd be re-tuning from scratch.

**Does it place trades for me?** No — it's a study. You place the protective stop with your broker based on the displayed stop distance.

**What's the difference between BUY and REBUY?** BUY is a qualified reversal or continuation; REBUY is a pullback recovery within an existing uptrend when no position is active.

## Verdict

This is a well-thought-out upgrade to the UT Bot formula. The H4 confirmation, consolidation filter and pullback re-entry logic solve real problems that the bare ATR trailing stop ignores, and the risk-management tiers are documented with unusual clarity. It loses a star for the sheer number of settings — a system this configurable invites over-tinkering — and for being so tightly bound to one timeframe. If you trade H1 swings and want a disciplined, all-in-one trend framework, it's a strong candidate. If you want a simple line, look elsewhere.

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
