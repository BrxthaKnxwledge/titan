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
- Cache: `titan-v10`.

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

## v9 — settlement lock + chart intel (2026-12-26)

Owner-approved display additions, all shadow/display weight 0 — none move
Titan %, PAPER/NO TRADE, forecast, gates, brains, or the record. Paper
only, exact Kalshi `floor_strike`, local 12-hour times, pull-to-refresh
and alive ticks preserved. Cache `titan-v9`.

- Resolution probability (shadow): settlement-lock % from spot−target
  distance, 1-minute sigma and time remaining, including the final-60s
  BRTI averaging effect (effective sigma shrinks inside the last minute).
  Capped 0.5–99.5%, never 100/0; complement and target-touch / no-touch
  chances shown alongside.
- Three-line confidence: Model (market-blind) / Market implied / Blended,
  each labeled UP %. Formula disclosed in UI: blended is the existing
  Titan read, ceiling-capped 70% model + 30% market; the blend alone
  proves no edge — edge is ask vs fair after fees.
- Locked initial call: first call seen on this device this window,
  immutable in localStorage keyed by ticker (device-local, labeled),
  shown vs the live read with held duration ticking.
- ON TRACK heartbeat: entry every ~10s while visible (spot−target $,
  time left, call-side % capped 99.5%, lock %), latest entries listed;
  pauses when the tab is hidden.
- Plain Gatekeeper action language: e.g. "HOLD — already priced in, ask
  X¢ vs fair Y¢, don't chase", thin-edge / weak-lean / stale-feed HOLDs,
  and PAPER wording when all gates pass. PAPER/NO TRADE logic unchanged.
- Telemetry panel: Kalshi volume, open interest, YES/NO bid-ask, last
  price, measured fetch latency (performance.now around the existing
  market/spot fetches), and a window progress bar — all from the market
  payload already fetched; missing fields are labeled unavailable, never
  invented. Direct Kalshi browser reads can be CORS-blocked; the market
  proxy is the path used.
- 1-minute sigma in $: RMS of 1-minute log returns over fetched Coinbase
  candles × spot, labeled an estimate; unavailable without enough
  candles. Sigma-to-close shown too.
- MTF confluence strip (shadow): 1m/5m/15m/30m/1h RSI + EMA fast/slow
  trend + agreement score, own-built and resampled honestly from the 60
  fetched 1-minute candles; thin higher-timeframe history (30m/1h) is
  labeled with bar counts / unavailable, never invented.
- Auto support/resistance: own-built swing highs/lows (5-candle
  fractals, clustered) plus volume-by-price POC; nearest above/below
  both spot and target with $ distance; R/S/POC bands drawn on chart.
- Pivot levels: classic pivots (P/R1/S1/R2/S2) from prior-30-minute OHLC,
  labeled as such because only 60 minutes of candles are fetched — not
  daily pivots. Pivot P band on chart.
- Paper signal markers: first Gatekeeper PAPER entry per window stored
  device-local (localStorage), never repainted, with TP/SL paper plan
  lines on the chart (±sigma / target invalidation, not orders), graded
  pending / ✓ / ✗ against official settlement.
- Volume bars under the chart with spike label (>2× 20-minute average;
  spike bars glow).
- OHLC + % change header: current 1-minute candle O/H/L/C and % change,
  plus window spot-vs-target %.

Verification (2026-12-26): extracted script passes `node --check`;
factor count still 1,000; live-count harness (core feeds stubbed,
same method before/after v9) unchanged — offline/no-record 717 live /
44 top-50 faces, stubbed+record 806 live / 47 faces (v8 README reported
701/847 under its richer stub/record method; v9 is display-only and does
not change factor liveness). No 100%/0% resolution strings — lock,
complement, touch and heartbeat percentages are capped 0.5–99.5%.
Phone verification still owner-side. Not deployed by this change.

## v10 — UI upgrades (2026-12-26)

Owner-approved display-only UI, phone-first, reduced-motion respected.
Obsidian/electric-blue/Cinzel/TITAN AWAKENS, Core/Radar/Brain 1000/
Record/Learn, settlement lock/MTF/S/R, brains/records/Gatekeeper/paper,
exact `floor_strike`, local 12-hour times and pull-to-refresh preserved.
Nothing here moves Titan %, PAPER/NO TRADE, gates, brains, or the record.
Cache `titan-v10`.

1. Sticky decision bar above the thumb nav: ▲/▼ side %, ask/max, PAPER/
   NO TRADE at thumb level; tap opens Core.
2. Glance mode toggle: huge % + arrow + spot-vs-target distance, ask/max,
   PAPER/NO, time left; collapses the rest of Core while on (persisted).
3. Window progress ring around the core gauge; final minute shifts to
   red with a "BRTI averaging decides" label.
4. Bottom thumb nav: the existing menu (already bottom-fixed; there was
   no top menu in Titan) gained shape icons, 57px targets and an active
   indicator — same buttons, same tab logic.
5. Swipe between tabs built in (horizontal intent only; never on the
   chart, inputs, or ticker; never fights pull-to-refresh). The v8 opt-in
   swipe is retired on first load so tabs cannot double-switch.
6. Animated numbers: sticky/glance % and ask tween to live values; the
   arrow flips when the side changes. Instant under reduced motion.
7. Chart crosshair tap/drag: price, local time, OHLC, vs-target and
   RSI14 at that candle (unavailable labeled under 15 candles), with
   line + dot; horizontal drag reads, vertical still scrolls.
8. Skeleton shimmer loading in the verdict card and chart instead of
   blank WAITING; no call invented while loading.
9. Tap-to-explain plain English on the gauge, call, PAPER pill, tiles,
   flow, ask/fair/max, gates, settlement-lock and chart-intel cards,
   record/book/brain stats and the equity curve, with the live value.
10. $5 equity sparkline in Record from graded PAPER windows in the
    existing device-local record (same fee math as the book), labeled
    device-local; collecting state until the first graded paper window.
11. Ticker tape under the header: BTC, ETH (+1h), funding, Fear & Greed
    from existing feeds only; unavailable labeled, never invented.
12. Colorblind-safe ▲ UP / ▼ DOWN / ◆ NO TRADE shapes (toggle persisted;
    the v8 colorblind palette remains in Learn) and a persisted
    S/M/L/XL text-size toggle in the Core toolbar.
13. Share card: 1080×1350 canvas PNG of call/record (WAIT card when no
    exact target), Web Share sheet when available, else download.

Verification (2026-12-26): extracted script passes `node --check`;
factor count still 1,000. Phone verification still owner-side.
Not deployed by this change.

### v10 first-screen decision cockpit (2026-12-26 08:29 ET)

Owner-approved display-only reorganize of Core top, same cache
`titan-v10` (no bump). Zero-scroll first viewport at ~390×844:
call side % + other side % (mini gauge beside it), grade/state chip
(display grade from leader % with a sync discount + ON TRACK/AT RISK,
weight 0), settlement-lock % chip (shadow, unavailable labeled),
full-width PAPER/NO TRADE action banner with the plain Gatekeeper
reason (e.g. HOLD — already priced in, don't chase), 6-tile grid
(target / spot + distance vs target / ask-max with fair / flip risk /
flow buyers-sellers / EV after fees per contract + $5 EV), top-3 why
chips from real live aligned brain factors (fewer than three =
unavailable labeled, weight 0), then the record / $5 book / Brain-live
strip, with the bottom nav visible. The sticky decision bar now hides
on Core (the cockpit replaces it there; it still shows on other tabs),
and the ticker tape, display tools, forecast/sync/cone/gates depth,
settlement, chart and intel sections sit below the cockpit — depth
preserved, no duplication at the top. Nothing here moves Titan %,
PAPER/NO TRADE, gates, brains, or the record. Paper only.

Verification (2026-12-26): extracted script passes `node --check`;
factor count still 1,000; DOM-stub harness exercised WAIT, PAPER and
weak/HOLD states (grade, EV, why-chip alignment/unavailable labeling,
banner class). Height budget at 390×844 ends the record strip well
above the fixed bottom nav. Phone verification still owner-side.
Not pushed/deployed by this change.
