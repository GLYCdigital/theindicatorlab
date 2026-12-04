---
title: "Opening Price Strength Algonorth Review — Trend Indicator"
date: 2026-12-05T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/opening-price-strength-algonorth.png"
tags:
  - "opening price strength algonorth"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Opening Price Strength [AlgoNorth] ranks every half-hour open by how often price respected it. Honest review of what it does and who it suits."
tv_script_url: "https://www.tradingview.com/script/lnISSfbN-Opening-Price-Strength-AlgoNorth/"
sources: ["https://www.tradingview.com/script/lnISSfbN-Opening-Price-Strength-AlgoNorth/"]
---
Most "opening range" tools mark one line at the session open and call it a day. Opening Price Strength [AlgoNorth] does something different: it tests every half-hour open of the New York day — up to 48 of them — against your chart's own history and ranks them by how often price respected each one. The premise is simple and not a little bit clever. Some opening prices act like a wall; others get sliced straight through. This tool tries to show you which is which.

As shown in the chart above, the output is a spectrum sitting to the right of price, a box on the chart itself, and a data panel. It's a context tool, not a signal generator — the author is upfront about that, and it's a point in the script's favour.

## What the spectrum actually tells you

The spectrum lays out every half-hour open your symbol trades, left to right through the day. The height of the curve at each one is how often it held. "Held" has a specific meaning here: price settled on one side of the half-hour open and no candle closed back through it inside the test window — six hours of trading by default, counted in candles.

The colour coding is where it earns its keep. Green means holding or held today, red means it broke, grey means price hasn't settled on a side yet, and a dotted top line means that half-hour open hasn't even printed today. A dotted "Now" line separates today-so-far from still-to-come. Behind the coloured curve sits a grey all-history curve, so you can see at a glance whether a half-hour open has held more often lately than it usually does.

That recent-versus-lifetime comparison is the smartest part of the design. It quietly warns you against the trap of trusting a ranking built on stale data.

## The box, the beads, the panel

On price, a translucent box marks the strongest half-hour open from the candle it prints on, with a dashed line at the exact price. It goes green while holding, red once a candle closes back through it, and stamps ✕ BROKE on that candle with the time and direction. Earlier days keep their boxes — ten by default — each marked HELD or BROKE at its end.

Under the spectrum, "streak beads" hang below each half-hour open: one bead per consecutive day held (green) or broken (red), up to seven. It's a small touch, but streaks matter to anyone who trades these levels — a level that's held for five days running tells you something a percentage alone doesn't.

The panel is where the numbers live: the half-hour open in use, its hold rate over recent days and all history, the days it held out of days tested, distance from price in points and ATR, current streak, the next strongest half-hour open, and how many of today's opens are holding. A status line reads things out plainly — "HOLDING ABOVE," "HELD BELOW," "BROKE," or "NOT SETTLED YET."

## How you'd actually use it

The workflow is straightforward. On auto, the script follows the strongest half-hour open on the chart, chosen at the start of each day from all history up to that point and held for the whole day. On manual, you pick your own — the 09:30 half-hour open is the obvious candidate for anyone trading the New York cash session. The spectrum always shows all of them, so you can compare your pick against the rest of the day.

The honest caveat, spelled out in the author's own notes: auto follows the top-ranked level, and the one on top has had a strong run, so its hold rate from here can come in a little under its record. The panel's recent-versus-all-history readout exists precisely so you can check that.

## Things worth knowing before you install

Two design choices matter. First, hold rates are measured on your candles — on timeframes up to 30 minutes from the chart's own closes, and from the 30-minute candles inside each chart candle above that. A lower timeframe has more closes inside the same window, so more chances to close back through, and a lower hold rate. That's by design, but it means you compare half-hour opens with each other on one timeframe, not across timeframes.

Second, ranking has thresholds: a half-hour open needs at least 10 tested days by default and must print on at least half of recent trading days. A thinly traded half hour sits on the floor of the spectrum and can't be picked, however well its few tests went. The panel flags "small sample" or "prints on few days" when a hold rate rests on little data.

It also only runs on intraday timeframes that divide evenly into 30 minutes, and on multiples of 30 minutes up to 4 hours. Outside that, the panel tells you which ones to use.

## Pros and cons

**Pros**
- Tests every half-hour open rather than a handful of fixed ones — the ranking does the work.
- The lifetime-versus-recent comparison is a genuinely useful sanity check on any level's record.
- Streak beads and the day-by-day box history give context a single percentage can't.
- Honest about its limits: no signals, flags small samples, explains the auto-pick caveat.
- Light/dark chart handling and per-setting tooltips suggest a cared-for build.

**Cons**
- Intraday-only and timeframe-restricted — swing traders on daily charts get nothing here.
- Everything updates on candle close, so on higher timeframes the spectrum can lag a lower one.
- The spectrum needs a New York clock in mind by default; markets crossing New York midnight need a time zone change to read cleanly.
- A context tool with no entry or exit logic — it won't tell you what to do, only where price has respected.

## Who it's for

Intraday traders — scalpers and short-term futures, FX or index traders who work around session opens — will get the most from this. If you already watch the New York open and care whether price holds above or below a given half-hour level, this gives you a measured record of that behaviour rather than a gut feel. Swing and position traders should look elsewhere.

## FAQ

**Does it generate buy or sell signals?** No. The author is explicit that it's a context tool showing which half-hour opens price has respected and how today's tests are going.

**Which timeframe should I use?** One that divides evenly into 30 minutes — 1, 5, 15 minutes, or multiples of 30 up to 4 hours. Compare half-hour opens on a single timeframe, since hold rates are timeframe-specific.

**Why is my hold rate lower on a 1-minute chart?** More closes inside the same test window means more chances to close back through the level. That's expected, not a bug.

**Can I follow the 09:30 open specifically?** Yes — switch to manual and select it. The spectrum still shows every half-hour open for comparison.

## Verdict

Opening Price Strength is a well-conceived, narrow tool. It doesn't try to be everything, it doesn't pretend to predict, and it builds its ranking from your own chart's history rather than a canned model. The spectrum's recent-versus-lifetime overlay and the streak beads are the kind of detail that separates a thoughtful build from a rehash of the opening-range idea.

The constraints are real: intraday only, timeframe-restricted, close-based updates, and a New York default clock to get your head around. If you trade session opens, though, it earns its place on the chart. ⭐⭐⭐⭐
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
