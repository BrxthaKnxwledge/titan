# Titan — BTC 15-Minute Analyzer

Exact static replica of Titan Space: Cinzel, TITAN AWAKENS hero/animation,
obsidian electric-blue, Core strength gauge, chart, Radar · Top 50,
Brain · 1000, Record, Learn. All 1,000 ranked ideas live in the shadow
brain; only top 50 show visually inside Gatekeeper, Settlement Anchor,
Flip / Surge Radar, Timeline, Node Map, and Next Echo. Pull-to-refresh
Titan orb (no words), always-live 1-second visible updates, alive glow /
needle / node-flow animations with reduced-motion guard.

- Exact Kalshi `floor_strike` target only; no target = no call, never estimated.
- Settlement: final 60-second BRTI average vs target, tie UP.
- Gatekeeper: edge ≥5¢ after fees, ask ≤ max price, feeds fresh;
  all pass + ≥55% = PAPER TRADE, otherwise NO TRADE.
- Confidence ceiling: market disagreement, stale feeds, wide spread, low
  sync and early-window uncertainty cap the shown probability. The side
  never flips from the ceiling; raw → capped is shown in Radar/Record.
- Timeline: 10,000 paths live + 1,000,000 deep check in Learn → Titan tools.
- Titan record separate, 0–0 epoch Dec 26, 2026 12:00 AM EST.
- Calibration shadow: temperature scaling fit on graded windows only,
  walk-forward Brier/log-loss vs raw Titan and vs market on the same
  windows, confidence bins + ECE. Shadow only; promotion review needs
  100+ graded windows, beating raw + market, and owner approval.
- Analog Ghosts: nearest graded windows by probability, market, sync,
  flow, distance-to-target, timing, flip and spread; current window
  excluded, shrunk toward the live call, collecting under 5 graded.
- Edge Proof: Titan vs market Brier/log-loss/accuracy on identical graded
  windows plus paper book. Beating 50/50 is not enough.
- More live factors: derived families from candles/state/record/feed health
  (EMA, RSI, MACD, Bollinger, ATR/volatility, VWAP, range/support, volume/
  POC, wick, regime/chop, timing/probability velocity, price/fee/Kelly,
  guards/alerts, evidence/sample/drift/streak/drawdown) join the wired
  shadow feeds. UI/Learn/Product surfaces that exist are labeled
  live-surface at weight 0; Fun/Community and unavailable feeds stay
  shadow at weight 0, never invented. Shadow/derived factors never move
  Titan %, PAPER/NO TRADE, forecast, or record.
- Shadow feeds wired (Node Map feed board): Kalshi book/trades, BRTI
  constituent books (Coinbase/Kraken/Gemini/Bitstamp/Crypto.com/Bullish;
  LMAX unavailable), tape CVD/whale/sweep/footprint, OKX + Bybit
  funding/OI/liquidations/long-short/basis, Polymarket, Deribit
  DVOL/skew/gamma-proxy/max pain, macro DXY/yields/equities/gold/oil/CME,
  calendar, ETH, dominance, Fear & Greed/social/trending, mempool/mining/
  stablecoin/active/MVRV. ETF flows, exchange netflows, SOPR, LMAX and
  Google Trends/borrow are labeled unavailable (keyed/no free feed),
  lean 0 / weight 0, never invented. Tiered polling with TTL cache,
  in-flight dedupe, stale-while-revalidate and negative caching.
- Promo/tiers UI in Learn: TITAN AWAKENS promo copy, Free vs Titan Pro
  $25/mo preview (7-day trial planned). Preview only — checkout is not
  configured, nothing is charged, same brain every tier, record never
  paywalled.
- Server record feed-ready: paste a published Titan server summary JSON
  URL in Learn; Titan validates `{record:{wins,losses,pending,pnl,brier,
  marketBrier,updatedAt},windows:[]}` and shows it separately, never
  merged with the device-local record. No feed configured = local only,
  honestly labeled.
- Minute-5 call format in Learn: window · target · Titan UP/DOWN · flip ·
  Sync · buyers/sellers · ask/fair/max · PAPER/NO TRADE · record · shadow
  coverage, with copy button. Before minute 5 it is labeled preview.
- Paper only. No orders, no guaranteed calls.
- Cache: `titan-v6`. Source only — not deployed by this build.

Static differences: GitHub record/factor grades are device-local until a
server summary feed is published (Space uses server recorder every 15
minutes), live values can differ by feed timing/CORS, and tools/promo/
tiers/server/minute-5 panels sit below the exact Learn cards.
