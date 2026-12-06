---
title: "Squeeze Momentum Release Statistics Dots3red Review"
date: 2026-12-04T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/squeeze-momentum-release-statistics-dots3red.png"
tags:
  - "squeeze momentum release statistics dots3red"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "Honest review of Squeeze Momentum Release Statistics: a squeeze histogram that keeps a scoreboard of how releases actually resolved on your chart."
tv_script_url: "https://www.tradingview.com/script/9hka9PuH-Squeeze-Momentum-Release-Statistics-Dots3Red/"
sources: ["https://www.tradingview.com/script/9hka9PuH-Squeeze-Momentum-Release-Statistics-Dots3Red/"]
---
Most squeeze indicators stop at the signal. This one asks a more uncomfortable question: after the squeeze released, did the move actually go anywhere? Squeeze Momentum - Release Statistics [Dots3Red] wraps the standard volatility squeeze into a self-scoring tool — it grades each release on your own chart and reports the hit rate. That's a different job than most momentum studies do.

## What it actually does

The core is the well-known squeeze: Bollinger Bands compressed entirely inside Keltner Channels, signaling unusually low volatility. Dots on the zero line flag whether the squeeze is on or off. A momentum histogram — a linear-regression measure of how far price sits from the middle of its recent range — is drawn in four colors depending on whether it's rising or falling and above or below zero.

The distinguishing part comes after the squeeze ends. The first bar after it releases is logged as a release, sorted by momentum direction (bullish or bearish) and by squeeze length (brief or extended). Each release is then graded against two levels fixed at that moment: a set ATR distance in the momentum direction counts as "worked," while a set ATR distance against it first — or the resolution window running out — counts as "failed." If both trigger on the same bar, it's graded as failed.

From there the script builds a scoreboard: how often releases of each type were followed by a meaningful move, split between brief and extended squeezes and between directions. Release labels carry the measured rate, and a dashboard on the price chart summarizes it.

## The honest-reporting angle

The reason this earns four stars rather than three is the premise. The usual squeeze rule — trade the release with momentum — is widely repeated and rarely checked. This indicator checks it, on your chart, with your settings. Plenty of releases fizzle or reverse, and the script's own documentation says so plainly. Having a running count of how often each bucket actually worked is more useful than another colored histogram.

The grading logic is also disciplined. Only one release of each type is graded at a time; a repeat that fires while one is still open is labeled but not counted, so the statistics aren't inflated by clustered signals. Releases are graded on confirmed bars only, so the numbers don't repaint.

## How to use it

Work through it in order. Start with the brief-versus-extended rows: on some charts the difference is large, on others it isn't there at all — the author says as much. Then compare bullish against bearish releases; on trending instruments one direction often works far better than the other.

The squeeze counter is the practical bridge to the stats. It shows how many bars the current squeeze has lasted, so you know which bucket a release would land in before it happens. From there, tune the target and stop to your own style — a larger target against a tight stop is a harder test and will usually lower the measured rate.

One framing the documentation insists on, and it's the right one: the rates describe how releases have behaved on this chart. They are not a prediction of the next one.

## Settings worth knowing about

The inputs are grouped sensibly. Squeeze settings cover the Bollinger and Keltner lengths and multipliers, plus the minimum squeeze length to count and the extended-squeeze threshold. Release grading exposes the ATR length, target and stop as multiples of ATR, the maximum bars to resolve, and a minimum-samples threshold before a rate is displayed — a sensible guard against reading a percentage off two or three instances. Visuals, dashboard position and three alerts (squeeze started, bullish release, bearish release) round it out.

## Pros and cons

**Pros**
- Answers a question most squeeze tools ignore: did the release actually work here?
- Separate accounting for brief and extended squeezes, and for bullish versus bearish.
- Non-repainting grading on confirmed bars, with a one-open-release-per-type rule that keeps the stats honest.
- The minimum-samples threshold stops you reading rates off a handful of cases.

**Cons**
- The statistics are only as good as the chart, timeframe and settings they came from — the documentation is explicit that they don't transfer.
- It's context, not a trigger. If you want an entry signal, this isn't one.
- The momentum histogram and squeeze detection are the standard Bollinger/Keltner implementation — nothing new there. The value is entirely in the scoreboard.

## Who it's for

Discretionary squeeze traders who already know the setup and want evidence about it before committing — particularly those deciding whether to bother with extended squeezes at all. It suits anyone who trades the 15-minute through daily range, where the documentation says squeezes behave sensibly. It does not suit traders looking for an automated signal, or anyone who wants the indicator to tell them what to do next.

## FAQ

**Does it repaint?** No. Releases are graded and labeled on confirmed bars only.

**Is a longer squeeze better?** Not necessarily. The tool exists partly to let you compare brief and extended rows on your own chart — the documentation notes the difference is large on some charts and absent on others.

**Why doesn't it count every release I see?** Only one release of each type is graded at a time. A repeat that fires while one is still open gets labeled but excluded from the statistics.

**What happens if price hits both the target and the stop on the same bar?** It counts as failed.

**Does it generate trade signals?** No. It's an analytical and visualization tool, and the documentation is clear that it doesn't constitute financial advice.

## Verdict

A squeeze indicator with a scoreboard is a genuinely useful idea, and this one implements it with the right restraints — confirmed bars, one open release per type, a sample-size guard. The squeeze and momentum math is standard, so you're paying in complexity for the statistics layer, and those statistics are only valid for the chart and settings that produced them. That's a real limitation, but it's an honest one, and it's stated up front. If you trade squeeze releases and have never checked whether they work on your instrument, this is worth the install. ⭐⭐⭐⭐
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
