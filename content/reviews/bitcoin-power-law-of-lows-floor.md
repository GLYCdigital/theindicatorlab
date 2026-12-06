---
title: "Bitcoin Power Law Of Lows Floor Review — Trend Indicator"
date: 2026-12-06T00:00:00+08:00
draft: false
type: reviews
image: "/screenshots/bitcoin-power-law-of-lows-floor.png"
tags:
  - "bitcoin power law of lows floor"
  - "trend"
  - "tradingview"
  - "indicator"
  - "review"
  - "trading"
categories:
  - "Trend"
  - Technical Analysis
rating: 4
description: "A power-law floor for Bitcoin fitted through historical bear-market lows with block height as the clock. Honest review of what it does and who it suits."
tv_script_url: "https://www.tradingview.com/script/EbB2Pk3O-Bitcoin-Power-Law-of-Lows-Floor/"
sources: ["https://www.tradingview.com/script/EbB2Pk3O-Bitcoin-Power-Law-of-Lows-Floor/"]
---
Most Bitcoin "floor" indicators are repackaged moving averages with a fancy name. This one is different in an important way: it fits a straight line through the lowest daily closes in Bitcoin's history on a log-log scale, using block height instead of calendar time as the x-axis. That single decision — block height as the clock — is what separates it from the crowd, because Bitcoin's supply schedule is a function of blocks, not days.

## What it actually plots

The script picks a set of historical lows, converts price and block height to log10, and runs a least-squares fit through them. Converted back to price, that line becomes the floor drawn on your chart. A dashed extension carries the same line into the future, with labels on 1 January of whichever years you select in the settings.

The default fit uses the lowest daily close of each bear market — Nov 2011, Jan 2015, Dec 2018, Nov 2022, and Jun 2026 (the lowest close so far this cycle). That produces a slope of 5.604 with an R² of 99.97%. Those numbers are stated in the description, and they're worth pausing on: an R² that high on a log-log fit is the reason the power-law crowd takes this model seriously. It doesn't prove anything about the future, but it does mean the line is not arbitrary.

## The fit options matter more than they look

You can switch which lows go into the regression, and each choice shifts the slope slightly:

- **Bear market lows + COVID** adds the March 2020 close. Slope 5.595, R² 99.96%.
- **100k-block windows** takes the lowest close in every 100,000-block window from block 100,000. Slope 5.488, R² 99.89%.
- **50k-block windows** does the same with 50,000-block windows. Slope 5.582, R² 98.99%.
- **Half epochs of 105k blocks** takes the lowest close in each half of a halving epoch. Slope 5.523, R² 99.59%.
- **Days since genesis** is a calendar-time alternative: P = 8.31e-17 × t^5.48, with t in days since 3 January 2009.

The practical takeaway is that the floor is not one fixed line — it's a family of lines, and the spread between them tells you how much the model depends on which lows you consider "real." A trader who only trusts bear-market lows will get a slightly different floor than one who trusts block-window minima. That's honest modelling, and the indicator surfaces the choice instead of hiding it.

## The block height table

Pine Script has no native block height, so the author carries a monthly table of Bitcoin's block height since January 2009, sourced from Coin Metrics block counts, and interpolates between months. Past the last row, it extrapolates using a "blocks per day" setting (144 = one block per 10 minutes). This is the kind of plumbing most published indicators skip, and it's the reason the x-axis is credible rather than approximate.

## What's on the table

The on-chart table reports the floor today, the current price, the distance to the floor, how long price has been below it (if it is), the estimated block height, and the floor on 1 January of your chosen years. You can reposition it. Two alert conditions ship with it — price crossing below the floor and crossing back above — and the description recommends running them with "Once per bar close," which is the right call for a daily-close-based model.

## How you'd actually use it

This is a macro context tool, not a signal generator. The floor is a reference line for asking "how stretched is price to the downside relative to Bitcoin's historical lows?" The distance-to-floor reading is the useful number: it tells you how much room there is before price revisits the model's lower bound. The cross-below and cross-above alerts turn the line into a regime marker — below the floor has historically been a deep-value zone, and the description is upfront that price has closed below it before, citing 2015–2016, March 2020, and late 2022.

## Pros

- Block height as the clock is the theoretically correct choice for a supply-driven asset, and it's implemented properly with a documented data source.
- Multiple fit options with published slopes and R² values — you can see exactly how sensitive the line is to input choice.
- Clean honesty in the notes: the author states it's a statistical fit, not a guarantee, and names the periods where price broke below.
- The table gives you the distance-to-floor number directly instead of making you eyeball it.
- Alerts are included and the author tells you the correct bar-close setting.

## Cons

- Made for BTC in USD only. The description says plainly the line has no meaning on other symbols, so it's a single-asset tool.
- Best viewed on a logarithmic scale — on a linear chart the line will look wrong, and that's a setup trap for newer users.
- The current cycle's low is provisional. The Jun 2026 point can still move if a lower close prints, which would shift the fit slightly.
- Extrapolated block height drifts from reality if actual block times deviate from the assumed rate, so the far-future dashed line carries that uncertainty.
- It's a floor, not a timing tool. Nothing here tells you when a bounce happens, only where the model says value sits.

## Who it's for

Long-horizon Bitcoin holders and accumulation-focused traders who want a defensible lower bound for planning entries, not intraday signals. Also useful for anyone doing power-law research who wants the fit done in Pine rather than a spreadsheet. If you trade altcoins or short timeframes, this isn't your tool.

## FAQ

**Does a touch of the floor mean buy?** No. The description explicitly notes price has closed below the line in several past periods. Treat it as a zone, not a trigger.

**Why block height instead of time?** Bitcoin's issuance is scheduled by block, not by calendar, so block height tracks supply more faithfully. The calendar-time variant is included for comparison.

**Can I use it on other pairs?** The author states it's built for BTC in USD and the line has no meaning elsewhere.

**Which fit should I use?** The description doesn't prescribe one. The bear-market default is the most curated; the block-window options are more mechanical. Compare the slopes and pick the one whose assumptions you accept.

## Verdict

A well-built, unusually transparent power-law floor. The block-height implementation, the published fit statistics, and the willingness to name the model's failures put it above most "magic line" scripts. It loses a star because it's a single-asset, log-scale-only tool with a provisional current-cycle low — genuinely useful for its niche, but not a complete system on its own.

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
