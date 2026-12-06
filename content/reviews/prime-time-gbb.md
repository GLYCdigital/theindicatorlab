---
title: "Prime Time Gbb Review — Trend Indicator"
date: 2026-12-06T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/prime-time-gbb.png"
tags:
  - "prime time gbb"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Prime Time [GBB] review: a session-volatility skyline that maps the busiest half hours of the trading day. Honest look at what it does and who it's for."
tv_script_url: "https://www.tradingview.com/script/OkHe8zag-Prime-Time-GBB/"
sources: ["https://www.tradingview.com/script/OkHe8zag-Prime-Time-GBB/"]
---
Most indicators try to tell you *which way* price will go. Prime Time [GBB] doesn't bother. It answers a narrower, more practical question: *when* is this market most likely to actually move? The answer arrives as a skyline of half-hour bars along the bottom of your chart, a live ruler against the last price, and a small card that tells you whether you're in prime time, a dead zone, or somewhere in between.

That's the whole pitch. No arrows, no signals, no direction. Just a map of when volatility tends to show up.

## What it actually measures

The day is chopped into 48 half-hour slots by exchange clock time. For each slot, the indicator takes the range of its 30-minute bar (high minus low, expressed as a share of the open) and averages it over the last 60 completed trading days. A slot needs bars on at least 5 of those days before it earns a value — otherwise it stays blank or shows WARMING UP. The profile is built from 30-minute data regardless of what timeframe your chart is on, and it refreshes once per trading day.

From there, each half hour gets a "heat" score: its usual range divided by the average across the half hours the market trades regularly. Heat 1.0 is the market's average half hour. At 1.25 or above, the slot is flagged as a prime window. At 0.75 or below, it's a dead zone. Everything else is normal.

That's a clean, honest design. It's not trying to be cleverer than it needs to be.

## The three on-chart pieces

**The skyline** is the visual centrepiece. One bar per half hour, coloured blue (quiet) through grey (average) to amber (busy) and orange (peak). Bars for slots already passed are drawn faint, and — importantly — each keeps the heat it had at the time rather than being redrawn with later data. Bars ahead of you are solid, extending 8 hours by default (adjustable from 1 to 24). The current half hour gets a two-part treatment: an outline at its usual height plus a solid bar showing the range so far, labelled with that range. The tallest bar in view is labelled with its usual move.

**The ruler** is a bracket to the right of the last candle, centred on the last price and sized to this half hour's usual range. It's a size, not a direction — roughly how far price typically travels from high to low in a half hour like this one. Stored as a share of price and converted to points, pips or percent at the last price, so it stays meaningful after a big trend.

**The card** gives you the state (PRIME TIME, NORMAL, DEAD ZONE, or WARMING UP), the usual move per half hour in large type, a bar showing how the current half hour compares to usual (8 blocks = usual), and what comes next — something like "Next busy window 14:30 · in 1h 20m". On a Friday outside crypto, if the next prime window falls after the close, the card says "after the weekend" so the weekend isn't counted as trading time.

## Pace — the most interesting part

Pace compares the current half hour's range so far against what a usual half hour has reached by the same minute. Because a half hour doesn't build its range evenly, this needs a reference curve — and the source is upfront that it comes from ES 1-minute data spanning 2011 to 2020, where roughly 24% of the final range is in place after the first minute and about 74% after fifteen. Pace 1.0 means on track for a usual half hour; 2.0 means running at twice the usual pace.

The live bar and the "so far" row are coloured by heat × pace, so a usually busy half hour that's running quiet shows cooler than its baseline heat would suggest. That combination — is it a busy slot, and is it actually delivering? — is more useful than either number alone.

## How you'd actually use it

The documented workflow is straightforward:

- **Plan screen time.** Be at the desk for prime windows; step away in dead zones.
- **Size stops against the ruler.** A 5-point stop in a half hour that usually moves 20 points sits inside the noise.
- **Read the pace.** A dead-zone half hour running at 2× is unusual; a prime window running at 0.5× isn't delivering.
- **Compare markets.** The same clock hour can be prime on one symbol and dead on another.

There are also alerts: a prime window opening, a configurable number of minutes before one (0 disables it), a dead zone beginning, and pace rising above a multiple of usual — 1.5× by default. One alert with "Any alert() function call", firing on bar close.

## Pros and cons

**Pros**
- Solves a genuinely useful problem — session timing — that most indicators ignore entirely.
- No repainting on the historical skyline. Past bars keep their original heat; only the live bar, range so far and pace update intraday. That's the right call and the source states it plainly.
- The heat × pace colouring is a smart way to surface "busy slot, quiet day" without adding clutter.
- Sensible handling of the weekend edge case and of thin hours (the "regularly traded" filter stops a Sunday reopen from dragging the average down).
- Clean settings surface: history, prime/dead thresholds, display toggles, move units (Auto/Points/Percent), and a time zone selector for the card.

**Cons**
- Intraday only — 1 to 30 minute charts. Anything else shows a message instead.
- The pace curve is ES-derived. The source itself says other markets build their half-hour range in a broadly similar way "but not identically," and that pace is noisy in the first minutes of a half hour. So the pace read on, say, a thin FX pair carries more uncertainty than the marketing-free description lets on.
- Scheduled news raises the average for that half hour even on days with no release — a structural quirk you have to remember when reading a spike around a known data time.
- Half hours follow exchange clock time, so markets whose busy hours track another country's clock shift by an hour around daylight-saving changes, and the 60-day average takes a few weeks to catch up.
- An average is an average. Any single day can be much quieter or busier, and none of this says anything about direction.

## Who it's for

Discretionary intraday traders who already have a method and just want to know when to be at the screen. Scalpers on futures and crypto who care about session timing. Anyone who's ever taken a setup during a dead lunch hour and watched it chop around until the stop got tagged — this is the indicator that would have told you not to bother. It is *not* for swing traders, position traders, or anyone hunting entries. There's nothing here to signal a trade.

## FAQ

**Does it repaint?**
No, not on history. Each half hour's values come only from the days before it, and past skyline bars keep the heat they had at the time. Only the live bar, range so far and pace change while the current half hour trades.

**Can I use it on a 1-hour chart?**
No. It works on intraday charts from 1 to 30 minutes; other timeframes show a message instead.

**What counts as "prime time"?**
Heat at or above 1.25. Dead zone is 0.75 or below. Both thresholds are adjustable.

**Why does pace look jumpy at the start of a half hour?**
The source acknowledges pace is noisy in the first minutes of a half hour. Give it a few minutes before trusting the multiple.

**Why does a half hour look busy around a rate decision even on quiet days?**
Scheduled news at a fixed time raises the average for that slot, even though most days have no release then. It's baked into the average by design.

## Verdict

Prime Time [GBB] does one thing and does it well: it tells you when this market usually moves, and whether the current half hour is living up to that. The no-repaint handling of history, the heat × pace colouring, and the weekend-aware "next busy window" logic all show someone thought about the edge cases. The ES-derived pace curve and the news-driven averaging quirk are real caveats, and the intraday-only restriction limits its audience — but for the trader it's aimed at, it's a genuinely useful piece of kit rather than another signal generator.

**⭐⭐⭐⭐ (4/5)** — excellent at what it claims, with honest limitations that the documentation doesn't hide.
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
