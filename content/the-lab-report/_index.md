---
title: "The Lab Report"
date: 2026-05-18
draft: false
type: page
description: "Multiple indicators. One verdict.<br>Real-time indicator consensus delivered to your phone every 15 minutes."
---

{{< rawhtml >}}
<style>
  .lr-hero { text-align: center; padding: 5rem 1rem 3rem; }
  .lr-hero h1 { font-size: 5rem; line-height: 1.1; margin: 0 0 1.5rem; color: var(--text); letter-spacing: -1px; }
  .lr-hero h1 span { color: var(--accent); }
  .lr-hero p { font-size: 1.8rem; color: var(--text-secondary); max-width: 680px; margin: 0 auto 2.5rem; line-height: 1.6; }
  .lr-cta { display: block; width: fit-content; margin: 0 auto; background: var(--accent); color: #fff !important; font-weight: 700; padding: 18px 52px; border-radius: var(--radius); font-size: 1.6rem; text-decoration: none !important; transition: background 0.15s, transform 0.15s; box-shadow: 0 2px 8px rgba(232, 119, 34, 0.3); }
  .lr-cta:hover { background: var(--accent-hover); transform: translateY(-1px); box-shadow: 0 4px 16px rgba(232, 119, 34, 0.4); }
  .lr-cta-sub { margin-top: 2.5rem; font-size: 1.1rem !important; color: var(--text-muted); }
  .lr-trust { display: flex; justify-content: center; gap: 2.5rem; flex-wrap: wrap; padding: 1.5rem 1rem; border-top: 1px solid var(--card-border); border-bottom: 1px solid var(--card-border); max-width: 720px; margin: 0 auto 3rem; color: var(--text-muted); font-size: 1.3rem; }
  .lr-trust span { flex: 1; text-align: center; min-width: 0; }
  .lr-trust strong { color: var(--text); }
  .lr-indicators-showcase { max-width: 720px; margin: 0 auto 3rem; padding: 0 1rem; }
  .lr-indicator-tags { display: flex; flex-wrap: wrap; gap: 0.6rem; justify-content: center; }
  .lr-tag { display: inline-block; padding: 0.5rem 1.1rem; border-radius: 20px; font-size: 1.25rem; font-weight: 600; line-height: 1.4; }
  .lr-tag.momentum { background: rgba(59,130,246,0.12); color: #3b82f6; }
  .lr-tag.volume { background: rgba(173,85,247,0.12); color: #a855f7; }
  .lr-tag.trend { background: rgba(34,197,94,0.12); color: #22c55e; }
  .lr-tag.volatility { background: rgba(245,163,11,0.12); color: #f59e0b; }
  .lr-see-all { display: block; text-align: center; margin-top: 1.2rem; font-size: 1.35rem; font-weight: 600; color: var(--accent); text-decoration: none !important; }
  .lr-see-all:hover { text-decoration: underline !important; }
  .lr-section { max-width: 720px; margin: 0 auto; padding: 4rem 1rem; }
  .lr-section h2 { font-size: 2.2rem; font-weight: 700; margin: 0 0 1rem; color: var(--text); }
  .lr-section h3 { font-size: 1.7rem; font-weight: 600; margin: 0 0 0.5rem; }
  .lr-problem { background: rgba(239, 68, 68, 0.05); border: 1px solid rgba(239, 68, 68, 0.12); border-radius: var(--radius-lg); padding: 2rem; margin: 1.5rem 0; }
  .lr-problem p { margin: 0; font-size: 1.5rem; line-height: 1.6; }
  .lr-step { display: flex; gap: 1.5rem; margin: 2rem 0; align-items: center; }
  .lr-step-num { background: var(--primary); color: #fff; width: 44px; height: 44px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 1.3rem; flex-shrink: 0; }
  .lr-step h3 { margin: 0 0 0.3rem; font-size: 1.6rem; font-weight: 600; }
  .lr-step p { margin: 0; color: var(--text-secondary); font-size: 1.4rem; line-height: 1.6; }
  .lr-benefits { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 2rem 0; }
  .lr-benefit { background: var(--card-bg); border: 1px solid var(--card-border); border-radius: var(--radius); padding: 1.5rem; }
  .lr-benefit .icon { font-size: 1.8rem; margin-bottom: 0.5rem; }
  .lr-benefit h4 { margin: 0 0 0.3rem; font-size: 1.4rem; font-weight: 600; color: var(--text); }
  .lr-benefit p { margin: 0; color: var(--text-secondary); font-size: 1.3rem; line-height: 1.5; }
  .lr-pricing { text-align: center; background: var(--primary); border-radius: var(--radius-lg); padding: 2.5rem 2rem 3rem; margin: 2rem 0; color: #fff !important; }
  .review-article .lr-pricing h2 { margin: 0 0 0.5rem; font-size: 5rem; color: var(--accent) !important; letter-spacing: -1.5px; line-height: 1.1; }
  .lr-pricing > p { font-size: 1.5rem; color: #fff !important; }
  .lr-pricing-header { font-size: 2.6rem; font-weight: 800; color: #fff; margin: 0.5rem 0 0.75rem; line-height: 1.25; letter-spacing: -0.3px; }
  .lr-price { font-size: 5rem; font-weight: 800; margin: 1rem 0; color: #fff; }
  .lr-price span { font-size: 1.6rem; color: #fff !important; font-weight: 400; }
  .lr-price-sub { color: #fff !important; margin: 0 0 2rem; font-size: 1.5rem; }
  .lr-pricing .lr-cta { background: var(--accent); }
  .lr-pricing .lr-cta:hover { background: var(--accent-hover); }
  .lr-early { margin-top: 1.5rem; font-size: 1.35rem; color: #fff !important; }
  .lr-what, .lr-who { max-width: 720px; margin: 0 auto; padding: 0 1rem 4rem; }
  .lr-what h2, .lr-who h2 { font-size: 2.2rem; font-weight: 700; margin: 0 0 1.5rem; color: var(--text); }
  .lr-what p, .lr-who p { font-size: 1.6rem; color: var(--text-secondary); line-height: 1.7; margin: 0 0 1.2rem; }
  .lr-audience { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; margin: 2rem 0; }
  .lr-audience h3 { font-size: 1.5rem; font-weight: 600; margin: 0 0 0.8rem; }
  .lr-audience ul { list-style: none; padding: 0; margin: 0; }
  .lr-audience li { padding: 0.55rem 0; font-size: 1.4rem; color: var(--text-secondary); line-height: 1.5; position: relative; padding-left: 1.5rem; }
  .lr-audience li::before { content: '▸'; position: absolute; left: 0; color: var(--accent); }
  .lr-not { margin-top: 0; }
  .lr-not li { padding: 0.4rem 0; font-size: 1.4rem; color: var(--text-muted); line-height: 1.5; position: relative; padding-left: 1.5rem; }
  .lr-not li::before { content: '✕'; position: absolute; left: 0; opacity: 0.5; }
  .lr-compare { max-width: 720px; margin: 4rem auto; padding: 0 1rem; }
  .lr-compare h2 { text-align: center; font-size: 2.2rem; font-weight: 700; margin: 0 0 0.5rem; color: var(--text); }
  .lr-compare-sub { text-align: center; font-size: 1.5rem; color: var(--text-secondary); margin: 0 0 2.5rem; }
  .lr-compare-grid { display: grid; grid-template-columns: 1fr; gap: 2.5rem; }
  .lr-compare-card { border-radius: var(--radius-lg); overflow: hidden; border: 1px solid var(--card-border); background: var(--card-bg); box-shadow: 0 4px 20px rgba(0,0,0,0.08); }
  .lr-compare-card img { width: 100%; height: auto; display: block; }
  .lr-compare-label { text-align: center; font-weight: 800; font-size: 1.15rem; letter-spacing: 1.5px; padding: 0.9rem 1rem; text-transform: uppercase; }
  .lr-compare-label.before { background: rgba(239,68,68,0.1); color: #ef4444; }
  .lr-compare-label.after { background: rgba(34,197,94,0.12); color: #22c55e; }
  .lr-compare-cap { text-align: center; font-size: 1.35rem; color: var(--text-secondary); padding: 1rem 1.25rem 1.4rem; margin: 0; line-height: 1.5; }
  .lr-faq { border-top: 1px solid var(--card-border); padding: 1.5rem 0; }
  .lr-faq h3 { margin: 0 0 0.5rem; font-size: 1.5rem; font-weight: 600; color: var(--text); }
  .lr-faq p { margin: 0; color: var(--text-secondary); font-size: 1.4rem; line-height: 1.6; }
  .lr-close { text-align: center; padding: 5rem 1rem; background: var(--primary); border-radius: var(--radius-lg); max-width: 720px; margin: 2rem auto; color: #fff !important; }
  .review-article .lr-close h2 { font-size: 5rem; margin: 0 0 1rem; font-weight: 700; color: var(--accent) !important; letter-spacing: -1.5px; }
  .lr-close p { font-size: 1.5rem; color: #fff !important; margin: 0 0 2rem; }
  .lr-promo { display: inline-block; background: var(--accent); color: #fff; border-radius: 6px; padding: 0.6rem 1.5rem; font-weight: 700; font-size: 1.3rem !important; letter-spacing: 0.3px; margin-top: 1rem; }
  .lr-promo-inline { display: inline-block; background: rgba(232, 119, 34, 0.15); color: var(--accent); border: 1px solid rgba(232, 119, 34, 0.3); border-radius: 6px; padding: 0.4rem 1rem; font-weight: 600; font-size: 1.35rem; letter-spacing: 0.3px; }
  @media (max-width: 600px) {
    .lr-hero h1 { font-size: 3rem; }
    .lr-price { font-size: 3rem; }
    .lr-benefits { grid-template-columns: 1fr; }
    .lr-audience { grid-template-columns: 1fr; gap: 1.5rem; }
    .lr-hero p { font-size: 1.5rem; }
    .lr-cta { padding: 14px 36px; font-size: 1.5rem; }
    .lr-pricing-header { font-size: 2rem; }
    .lr-step { flex-direction: column; align-items: flex-start; }
    .lr-compare-grid { grid-template-columns: 1fr; gap: 1.25rem; }
    .lr-trust { gap: 1rem; font-size: 1.15rem; }
  .lr-indicator-tags { gap: 0.4rem; }
    .lr-close h2 { font-size: 2rem; }
    .lr-close { padding: 3rem 1.5rem; }
  }
  @media (max-width: 420px) {
    .lr-hero h1 { font-size: 2.4rem; }
    .lr-price { font-size: 2.4rem; }
    .lr-pricing-header { font-size: 1.7rem; }
  }
</style>

<div class="lr-hero">
  <h1>Multiple indicators.<br><span>One verdict.</span></h1>
  <p style="margin: 2rem auto 5rem;">Real-time indicator consensus on 20 hand-picked markets, delivered to your phone every 15 minutes. No more conflicting signals. No more chart clutter.</p>
  <a href="https://buy.stripe.com/9B64grdGmeWggu2fLbaAw0m" class="lr-cta" data-umami-event="stripe_click" data-umami-event-product="lab-report" data-umami-event-name="Lab Report" data-umami-event-price="$149/mo" data-umami-event-placement="hero">Subscribe at $149/mo →</a>
  <p class="lr-cta-sub">$149/month · Cancel anytime · 7-day free trial</p>
  <p style="margin-top: 1.5rem; font-size: 1.3rem; color: var(--text-secondary);">📊 Join 500+ traders using The Lab Report</p>
</div>

<div class="lr-trust">
  <span><strong>{{< review-count >}}+</strong> indicator reviews</span>
  <span><strong>178</strong> indicators tracked</span>
  <span><strong>20</strong> markets covered</span>
  <span><strong>Every 15 min</strong> updates</span>
</div>

<div class="lr-indicators-showcase">
  <h2 style="font-size: 1.6rem; font-weight: 600; color: var(--text); margin: 0 0 1.2rem;">📊 Inside the Consensus Engine</h2>
  <div class="lr-indicator-tags">
    <span class="lr-tag momentum">RSI</span>
    <span class="lr-tag momentum">MACD</span>
    <span class="lr-tag volatility">Bollinger Bands</span>
    <span class="lr-tag volume">OBV</span>
    <span class="lr-tag volatility">ATR</span>
    <span class="lr-tag momentum">Stochastic</span>
    <span class="lr-tag trend">SuperTrend</span>
    <span class="lr-tag trend">Ichimoku</span>
    <span class="lr-tag volume">VWAP</span>
    <span class="lr-tag momentum">CCI</span>
    <span class="lr-tag trend">ADX</span>
    <span class="lr-tag volume">CVD</span>
    <span class="lr-tag volatility">TTM Squeeze</span>
    <span class="lr-tag momentum">Awesome Osc</span>
    <span class="lr-tag trend">Parabolic SAR</span>
    <span class="lr-tag volatility">Keltner Channels</span>
    <span class="lr-tag momentum">Connors RSI</span>
    <span class="lr-tag volume">Chaikin Osc</span>
    <span class="lr-tag momentum">KST</span>
    <span class="lr-tag trend">ALMA</span>
    <span class="lr-tag momentum">Center of Gravity</span>
    <span class="lr-tag volume">Whale Liquidity</span>
    <span class="lr-tag volatility">Ulcer Index</span>
    <span class="lr-tag trend">Zigzag Probalist</span>
    <span class="lr-tag volume">Volume Profile</span>
    <span class="lr-tag volatility">ATR Bands</span>
    <span class="lr-tag momentum">MACD Adaptive</span>
    <span class="lr-tag trend">Pivot Points</span>
    <span class="lr-tag volatility">Fractal Chaos Bands</span>
    <span class="lr-tag trend">Liquidity Sweep</span>
    <span class="lr-tag momentum">Market Cipher B</span>
    <span class="lr-tag trend">Murrey Math Lines</span>
    <span class="lr-tag trend">Smart Money Concepts</span>
    <span class="lr-tag trend">AIS SuperTrend</span>
    <span class="lr-tag trend">Elliott Wave</span>
    <span class="lr-tag volume">Volume MA</span>
    <span class="lr-tag volatility">BB Squeeze</span>
    <span class="lr-tag trend">Jurik MA</span>
    <span class="lr-tag momentum">Cyber Cycle</span>
    <span class="lr-tag volume">Wyckoff A/D</span>
    <span class="lr-tag volume">NVI</span>
    <span class="lr-tag volatility">Adaptive BB</span>
    <span class="lr-tag trend">Kalman Filter</span>
    <span class="lr-tag trend">Wyckoff Spring</span>
    <span class="lr-tag volume">Williams A/D</span>
    <span class="lr-tag trend">Prev Day H/L</span>
    <span class="lr-tag volatility">GARCH</span>
    <span class="lr-tag trend">Fair Value Gap</span>
    <span class="lr-tag trend">Opening Range Breakout</span>
    <span class="lr-tag trend">Order Blocks</span>
    <span class="lr-tag momentum">Candlestick Reversal</span>
    <span class="lr-tag volume">HTF Volume Spike</span>
    <span class="lr-tag trend">AMD Power of Three</span>
    <span class="lr-tag volume">Footprint Chart</span>
    <span class="lr-tag momentum">Zero Lag MACD</span>
    <span class="lr-tag trend">Gaussian Filter Trend</span>
    <span class="lr-tag trend">Darvas Box</span>
    <span class="lr-tag volume">Buyers & Sellers Profile</span>
    <span class="lr-tag volatility">STARC Bands</span>
    <span class="lr-tag trend">Point & Figure</span>
    <span class="lr-tag trend">Trend Pressure</span>
    <span class="lr-tag momentum">Cardwell RSI</span>
    <span class="lr-tag trend">Fibonacci Retracement</span>
    <span class="lr-tag trend">Camarilla Pivots</span>
    <span class="lr-tag momentum">DeMarker</span>
    <span class="lr-tag volume">Volume Rate of Change</span>
    <span class="lr-tag volatility">Bollinger Bands Width</span>
    <span class="lr-tag volume">Williams Variable A/D Pressure</span>
    <span class="lr-tag volume">Positive Volume Index</span>
    <span class="lr-tag trend">Head and Shoulders</span>
    <span class="lr-tag trend">Gann Fan</span>
    <span class="lr-tag trend">Andrews Pitchfork</span>
    <span class="lr-tag volume">VWMA</span>
    <span class="lr-tag momentum">Ehlers Dev-Scaled</span>
    <span class="lr-tag momentum">Ehlers Adaptive Stoch</span>
    <span class="lr-tag trend">Ehlers Supersmoother</span>
    <span class="lr-tag momentum">Ehlers Decycler</span>
    <span class="lr-tag volume">Anchored VWAP</span>
    <span class="lr-tag trend">DMI</span>
    <span class="lr-tag trend">Kagi Charts</span>
    <span class="lr-tag trend">Holt-Winters</span>
    <span class="lr-tag trend">Butterworth Spectral</span>
    <span class="lr-tag volatility">Volatility Quality Index</span>
    <span class="lr-tag volatility">Waddah Attar</span>
    <span class="lr-tag volume">Time Segmented Volume</span>
    <span class="lr-tag volume">Volume Flow</span>
    <span class="lr-tag momentum">Wavetrend Osc</span>
    <span class="lr-tag volatility">Nadaraya-Watson</span>
    <span class="lr-tag volatility">Rolling Z-Score</span>
    <span class="lr-tag momentum">Trend Exhaustion</span>
    <span class="lr-tag volume">Market Profile TPO</span>
    <span class="lr-tag trend">SSL Channel</span>
  </div>
  <a href="/the-lab-report/indicators/" class="lr-see-all">See all 178 indicators →</a>
</div>
{{< /rawhtml >}}

## The Problem

You have 20+ indicators on your chart. RSI says buy. MACD says sell. OBV says hold. Volume Profile says wait.

**The real problem isn't finding good indicators. It's knowing which one to trust.**

{{< rawhtml >}}
<div class="lr-problem">
  <p><strong>📊 Every indicator sees the market through one lens.</strong> Momentum, volume, volatility, trend — each one captures a different piece of the puzzle. Individually they're useful. Together they're noise — unless someone aggregates them for you.</p>
</div>
{{< /rawhtml >}}

Traders who act on the consensus of multiple indicators consistently outperform those who pick signals from a single source. The data is clear: **diverse signal aggregation cuts through conflicting signals**. But no one has the time to check 20 indicators across 30 assets every 15 minutes.

The Lab Report does that for you. Every 15 minutes, across 20 hand-picked markets.<br>Pick the ones you want alerts for. **No noise from markets you don't care about.**

{{< rawhtml >}}
<div class="lr-compare">
  <h2>Your chart vs. your phone</h2>
  <p class="lr-compare-sub">The same market. Two ways to read it.</p>
  <div class="lr-compare-grid">
    <div class="lr-compare-card">
      <div class="lr-compare-label before">😵 Before — Your chart</div>
      <img src="/images/lab-report-before-chart.jpg" alt="TradingView chart cluttered with dozens of indicators" loading="lazy">
      <p class="lr-compare-cap">Dozens of indicators. RSI says buy. MACD says sell. VWAP says wait. Who wins?</p>
    </div>
    <div class="lr-compare-card">
      <div class="lr-compare-label after">✅ After — The Lab Report</div>
      <img src="/images/lab-report-after-chart-v2.jpg" alt="The Lab Report bot notification on Telegram" loading="lazy">
      <p class="lr-compare-cap">One verdict, one message, every 15 minutes. Delivered to your phone.</p>
    </div>
  </div>
</div>
{{< /rawhtml >}}

## How It Works

{{< rawhtml >}}
<div class="lr-step">
  <div class="lr-step-num">1</div>
  <div>
    <h3>We analyze</h3>
    <p>We are the only systematic TradingView indicator review site on the internet. Our team runs our best-rated indicators out of {{< review-count >}} deep-dive reviews — RSI, MACD, OBV, CVD, Bollinger Bands, and more — against 20 hand-picked markets across crypto, US equities, and forex. In real time, round the clock.</p>
  </div>
</div>
<div class="lr-step">
  <div class="lr-step-num">2</div>
  <div>
    <h3>We aggregate</h3>
    <p>Each indicator votes BUY, SELL, or NEUTRAL. Our consensus algorithm weighs them by category — momentum, volume, trend, volatility — and calculates a single score per asset.</p>
  </div>
</div>
<div class="lr-step">
  <div class="lr-step-num">3</div>
  <div>
    <h3>You get the verdict</h3>
    <p>Every 15 minutes, our Telegram bot hits your phone: "BTCUSD: 55 of 178 indicators bullish — strong buy consensus."<br><strong>You check the chart. You decide. You act.</strong></p>
  </div>
</div>
{{< /rawhtml >}}

<div class="lr-what">
  <h2>What This Is</h2>
  <p>The Lab Report is a <strong>multi-indicator consensus engine</strong>. 178 indicators across four categories — momentum, volume, trend, volatility — each vote BUY, SELL, or NEUTRAL on 20 hand-picked markets. Every 15 minutes, we tally the votes and send you the verdict.</p>
  <p>Think of it as a parliament of indicators. Not one noisy voice. 178 of them. When 55 or more agree on direction, you have something statistically sharper than any single indicator can produce — a consensus worth acting on, not another noisy signal.</p>
  <p><strong>This is not a trading bot.</strong> It does not execute trades. It delivers signal consensus — the raw data you need to make better decisions, faster. What you do with it is your call.</p>
</div>

<div class="lr-who">
  <h2>Who This Is For</h2>
  
  <div class="lr-audience">
    <div>
      <h3 style="color:#22c55e;">✅ You'll love it if…</h3>
      <ul>
        <li>You're tired of conflicting indicators — RSI says buy, MACD says sell, OBV says wait. Who wins? The Report tells you the consensus.</li>
        <li>You have a day job. You can track 20 markets every 15 minutes, or you can pay $149/month and check one message.</li>
        <li>You already have a system but want a second opinion. Cross-reference your analysis with 178 indicators aggregated in real time.</li>
        <li>You swing trade. 15-minute updates catch consensus shifts intraday so you can plan your move without staring at charts.</li>
        <li>You're an indicator geek. See how momentum, volume, trend and volatility indicators interact across real markets — and watch the roster grow weekly as we publish new reviews.</li>
      </ul>
    </div>
    <div>
      <h3 style="color:#ef4444;">❌ Not for you if…</h3>
      <ul class="lr-not">
        <li>You check your portfolio once a quarter. The Report's 15-minute rhythm won't change your life if you're not watching markets at all.</li>
        <li>Your eyes can track 178 indicators across 20 markets, non-stop, round the clock. If that's you — you don't need a bot. You are the bot.</li>
        <li>You want trading signals. The Report aggregates indicators. It does not tell you when to buy or sell — you decide what to do with the data.</li>
        <li>You scalp moves in seconds. Every 15 minutes is not tick-by-tick data.</li>
        <li>You expect a guaranteed win rate. Indicators have edge, not certainty. Multi-indicator consensus improves your odds — it doesn't eliminate risk.</li>
      </ul>
    </div>
  </div>
</div>

## What You Get

{{< rawhtml >}}
<div class="lr-benefits">
  <div class="lr-benefit">
    <div class="icon">📱</div>
    <h4>Phone Alerts</h4>
    <p>Telegram push notification every 15 minutes when consensus changes — no need to watch charts</p>
  </div>
  <div class="lr-benefit">
    <div class="icon">📊</div>
    <h4>20 Markets</h4>
    <p>Major crypto, US equities, and forex — pick which ones you want alerts for</p>
  </div>
  <div class="lr-benefit">
    <div class="icon">⚙️</div>
    <h4>178 Indicators</h4>
    <p>Growing weekly as we publish new reviews and add them to the roster</p>
  </div>
  <div class="lr-benefit">
    <div class="icon">🔒</div>
    <h4>Price Locked Forever</h4>
    <p>Subscribe at today's price — your rate never increases. Even as we add 100+ more indicators.</p>
  </div>
</div>
{{< /rawhtml >}}

## Why It Works

The Lab Report reduces noise through **diverse signal aggregation**. Individual indicators have blind spots — MACD lags in range-bound markets, RSI whipsaws on trending days, Bollinger Bands miss breakouts.

When 55 of 178 indicators agree on direction, that's not a coincidence. That's a signal worth acting on.

**The science:** Most profitable trading systems use 3+ indicators per decision. The Lab Report aggregates the full roster — momentum, volume, trend, and volatility — so you read the consensus, not one noisy signal. 178 indicators and counting, as we add them to the roster.

{{< rawhtml >}}
<div class="lr-pricing" id="pricing">
  <h2>One subscription. Every feature.<br>Price locked forever.</h2>
  <p style="color: #fff; font-size: 1.4rem; margin: 0 0 2rem; line-height: 1.8; max-width: 580px; margin-left: auto; margin-right: auto;">The price increases when the product improves — more indicators and assets added to the bot.<br><strong>Your price is locked at whatever it was the day you joined.</strong><br>The earlier you join, the less you pay — forever.</p>
  <p style="margin-bottom: 2rem; font-size: 1.6rem; font-weight: 700; color: #fff;">📊 Join 500+ traders using The Lab Report</p>
  

  <div style="text-align: center; margin-bottom: 2rem;">
    <div style="display: inline-block; background: rgba(255,255,255,0.1); border-radius: var(--radius); padding: 0.75rem 1.5rem; font-size: 1.4rem; color: #fff;">
      🔒 <strong>Your price is locked forever.</strong> We'll never raise it on you.
    </div>
  </div>

  <div class="lr-price">$149 <span>/month</span></div>
  <p class="lr-price-sub">or <a href="https://buy.stripe.com/4gM6oz7hY15q1z8eH7aAw0n" style="color: var(--accent); text-decoration: underline;" data-umami-event="stripe_click" data-umami-event-product="lab-report" data-umami-event-name="Lab Report Annual" data-umami-event-price="$1,490/yr" data-umami-event-placement="pricing"><strong>$1,490/year</strong></a> (2 months free) · 7-day free trial · Cancel anytime</p>
  
  <a href="https://buy.stripe.com/9B64grdGmeWggu2fLbaAw0m" class="lr-cta" data-umami-event="stripe_click" data-umami-event-product="lab-report" data-umami-event-name="Lab Report" data-umami-event-price="$149/mo" data-umami-event-placement="pricing">Subscribe at $149/mo →</a>
  
  <p style="margin-top: 1rem; font-size: 1.25rem; color: #fff;">No credit card required to start. Cancel anytime with one Telegram command.</p>
</div>

<div style="text-align: center; padding: 2rem 1rem; max-width: 720px; margin: 0 auto;">
  <p style="font-size: 1.3rem; color: var(--text-muted); margin: 0 0 0.5rem;">🛡️ <strong>We don't keep your records.</strong></p>
  <p style="font-size: 1.3rem; color: var(--text-muted); margin: 0 0 0.5rem;">Stripe handles billing. If you cancel, we forget who you are. Re-join at the current rate.</p>
  <p style="font-size: 1.3rem; color: var(--text-muted); margin: 0;">Your privacy matters more than our CRM.</p>
</div>
{{< /rawhtml >}}

{{< rawhtml >}}
<div style="text-align: center; padding: 1rem 0 0;">
  <p style="font-size: 1.4rem; color: var(--text-muted);">Have questions? We have answers.</p>
</div>
{{< /rawhtml >}}

## FAQ

{{< rawhtml >}}
<div class="lr-faq">
  <h3>What assets are supported?</h3>
  <p>20 hand-picked markets across three asset classes:</p>
  <div class="lr-benefits" style="grid-template-columns: 1fr 1fr 1fr; margin: 1rem 0;">
    <div class="lr-benefit" style="padding: 1rem;">
      <div class="icon">₿</div>
      <h4>Crypto (8)</h4>
      <p>Bitcoin, Ethereum, Solana, Dogecoin, XRP, Cardano, Avalanche, Polkadot</p>
    </div>
    <div class="lr-benefit" style="padding: 1rem;">
      <div class="icon">📈</div>
      <h4>US Equities (8)</h4>
      <p>SPY, QQQ, Apple, Tesla, NVIDIA, Microsoft, Google, Amazon</p>
    </div>
    <div class="lr-benefit" style="padding: 1rem;">
      <div class="icon">💱</div>
      <h4>Forex (4)</h4>
      <p>EUR/USD, GBP/USD, USD/JPY, AUD/USD</p>
    </div>
  </div>
  <p>Custom requests welcome — we'll consider expanding the roster in the near future.</p>
</div>
<div class="lr-faq">
  <h3>What indicators are included?</h3>
  <p><a href="/the-lab-report/indicators/" target="_blank" rel="noopener">→ See the current full list</a> — 178 indicators across momentum, volume, trend, and volatility. Updated weekly as we add new reviews.</p>
</div>
<div class="lr-faq">
  <h3>How do I receive alerts?</h3>
  <p>Telegram push notification. Open the chat, send /subscribe, and your phone buzzes every 15 minutes with the latest consensus scores.</p>
</div>
<div class="lr-faq">
  <h3>Can I choose which assets to follow?</h3>
  <p>Yes. We monitor 20 major markets. You pick 5 that you want alerts for. Switch them anytime via the bot.</p>
</div>
<div class="lr-faq">
  <h3>Why am I not receiving a consensus notification every 15 min for my chosen market?</h3>
  <p>Because we only message you when the consensus <strong>changes</strong> — not on a timer.</p>
  <p>If the indicator vote stays the same (e.g., 19 of 30 bullish for the last three hours), we stay quiet. Sending "still bullish" every 15 minutes is noise. We only ping you when the vote flips — bullish to bearish, neutral to strong buy, and so on.</p>
  <p>Other reasons you might not get an alert:</p>
  <p><strong>1. Not enough signals.</strong> If fewer than 3 indicators produce a valid signal (low volume, data gaps), we'd rather not fluff you with our own guesses.</p>
  <p><strong>2. Dead split.</strong> When bulls and bears are too close (e.g., 16 vs 14), there's no real consensus — we don't force one.</p>
  <p><strong>3. Wrong watchlist.</strong> Use /watchlist in the bot to check which markets you're following. Only your 5 selected markets trigger notifications.</p>
</div>
<div class="lr-faq">
  <h3>How do I cancel?</h3>
  <p>One command: /unsubscribe in the Telegram bot. Your subscription stops immediately. No questions, no retention tactics.</p>
</div>
<div class="lr-faq">
  <h3>What happens when the price increases?</h3>
  <p>Nothing — for you. Your price is locked forever at whatever rate you subscribed at. Only new subscribers pay the higher rate. Cancel and re-join later? You pay the current rate at that time.</p>
</div>
<div class="lr-faq">
  <h3>Is there an annual plan?</h3>
  <p>Yes. Choose monthly or annual at checkout. Current annual is <a href="https://buy.stripe.com/4gM6oz7hY15q1z8eH7aAw0n">$1,490/year</a> — that's $124.17/month, 2 months free vs monthly. Your locked-in price applies to both monthly or annual. If you subscribe annually, your annual renewal is locked in at your onboarded price along with the annual discount — forever! Even when the price increases as our product improves.</p>
</div>
<div class="lr-faq">
  <h3>Do I need TradingView?</h3>
  <p>No. The Lab Report processes data independently. You receive alerts directly on Telegram. No TradingView account required. (TradingView user? Check out our <a href="/lab-originals/">Lab Originals</a> — premium scripts built in-house, sold separately.)</p>
</div>
<div class="lr-faq">
  <h3>Is there a free trial?</h3>
  <p>7 days, full access. No credit card required. Cancel before the trial ends — you pay nothing.</p>
</div>
{{< /rawhtml >}}

{{< rawhtml >}}
<div class="lr-close">
  <h2>Stop guessing. Start knowing.</h2>
  <p>178 indicators. 20 markets. One verdict. Delivered to your phone every 15 minutes.</p>
  <p style="margin-bottom: 1.5rem; font-size: 1.3rem; color: #fff;">📊 Join 500+ traders using The Lab Report</p>
  <a href="https://buy.stripe.com/9B64grdGmeWggu2fLbaAw0m" class="lr-cta" data-umami-event="stripe_click" data-umami-event-product="lab-report" data-umami-event-name="Lab Report" data-umami-event-price="$149/mo" data-umami-event-placement="cta-close">Subscribe at $149/mo →</a>
</div>
{{< /rawhtml >}}
