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
  stablecoin/active/MVRV. ETF flows, exchange netflows, SOPR/holder supply, LMAX,
  Google Trends/borrow and on-chain cohort/cost-basis are labeled unavailable (keyed/no free feed),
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
- Cache: `titan-v8`.

Static differences: GitHub record/factor grades are device-local until a
server summary feed is published (Space uses server recorder every 15
minutes), live values can differ by feed timing/CORS, and tools/promo/
tiers/server/minute-5 panels sit below the exact Learn cards.

## v7 — more real feeds (2026-12-26)

Brain header now shows the honest breakdown: X live · Y awaiting data ·
shadow weight 0. New public no-key feed families (all shadow, weight 0,
Brier-graded, never move the call): Hyperliquid funding/OI/book/tape,
Binance Vision spot book/tape (futures geo-blocked, labeled), multi-venue
tape (Kraken/Bitstamp/Crypto.com/OKX; Gemini tape no CORS, labeled),
venue stats (Coinbase/Gemini/Crypto.com/Deribit index), OKX spot,
Deribit perp, FX DXY-approximation from ECB daily rates + gold/silver
spot (yields/equities/oil still no CORS source, labeled), and on-chain
plus (block height/halving countdown, projected block fees, Lightning,
Bitcoin chain TVL). Tape now reports size distribution, prints/sec, jump
prints and 1-second OHLC; books report depth slope; Kalshi depth reports
a labeled churn proxy (not true cancels); Fear & Greed carries 7d/30d
history; CoinMetrics adds tx/day. Derived analytics from candles/state/
record: ADX, stochastic, OBV, flow toxicity, horizon stack, Bayesian
intra-window path, base rates, Titan−market residual, NO TRADE would-be
book, accuracy-by-confidence, early-vs-late, moon phase (context only).
Learn tab gained a plain-words lessons card. Still unavailable weight 0,
never invented: LMAX, ETF flows, exchange netflows, SOPR, Google
Trends/borrow rates, cohort data. Harness (same method before/after):
offline 497 → 646 live, stubbed-live+record 625 → 806, top-50 faces
50/50 when feeds answer. Phone verification still owner-side.

## v8 — real surfaces + derived proxies (2026-12-26)

Learn tab gained working device-local surfaces (below the exact Learn
cards; layout/order Core/Radar/Brain/Record/Learn unchanged): large-text,
one-hand thumb, compact landscape, high-contrast, colorblind-safe,
density, privacy blur, professional mode, silent alarm border, haptic
alerts, swipe tab navigation, panel pinning, gesture tutorial,
print-friendly report/workbook, per-panel font size, command palette,
keyboard shortcuts (1–5), layout presets, tap-a-number explainer,
synced chart crosshair, window notes/favorites, lesson bookmarks with
export/import sync code, learning path by goal, risk-profile quiz,
onboarding skill check, creator lesson kit, invite link, strategy
watchlist, paper trophy case, quarterly skill report, coach review
queue, empty-state coach, feature request board, early feature voting,
and scheduled record-export reminders (in-app only). Derived factors
from data already fetched: Feature Graveyard/Birth, Titan Wrapped,
Echo Chamber, Signal Alchemy, Calibration Compass, Kalshi resting-size
book depth/imbalance, core-venue (Coinbase/Kraken) spread + Coinbase
premium + BRTI divergence warning, regime aura, equal-volume buckets,
and time-decay reminder — all shadow, weight 0, Brier-graded, never
moving Titan %/PAPER/NO TRADE/record. Keyword honesty fixes: Exchange
Netflow no longer mislabeled ETF ("nETF low"), receipt/clock/alert
factors no longer matched as calibration ("rECEipt"), trailing-equity
floor is record math not macro, and on-chain cohort/cost-basis is now
its own unavailable family (weight 0, never invented) alongside ETF
flows, exchange netflows, SOPR/holder, LMAX, Google Trends/borrow,
astrology/tarot/voice/widget and Fun/Community. Harness (same method
before/after; stubbed-live excludes unavailable families incl. cohort):
offline 646 → 701 live, stubbed-live+record 806 → 847, top-50 faces
41 → 42 offline and 50/50 when feeds answer. Cache `titan-v8`.
Phone verification still owner-side.
