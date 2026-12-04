# Crypto Prediction Analyst (`CDNA-15M v1.1`)

A zero-backend, single-file quantitative prediction terminal and 24/7 historical audit tracker for **15-minute binary crypto event contracts** (`$10.00` max payout) across **BTC, ETH, SOL, XRP, and DOGE**.

Built to model **Crypto.com | Derivatives North America (CDNA)** trimmed-midpoint settlement mechanics alongside **Kalshi** 15-minute target strikes and **Coinbase** real-time WebSocket market data—ready to host directly on **GitHub Pages**.

---

## Key Features (v1.1)

* **5-Asset Live Streaming (`BTC`, `ETH`, `SOL`, `XRP`, `DOGE`):** Subscribes simultaneously to Coinbase Exchange WebSocket (`ticker` + `heartbeat` channels with a `3.2s` watchdog reconnect and `150ms` throttled `requestAnimationFrame` rendering) and REST fallback feeds (`BTC-USD`, `ETH-USD`, `SOL-USD`, `XRP-USD`, `DOGE-USD`) with automatic decimal precision (`2` decimals for BTC/ETH/SOL, `4` for XRP, `5` for DOGE).
* **CDNA 20% Trimmed-Midpoint Settlement Engine:** Maintains a rolling 25-quote bid/ask midpoint buffer per asset, trimming the top 20% (5 highest) and bottom 20% (5 lowest) quotes and averaging the middle 15 midpoints to mirror CDNA's official Expiration Value methodology.
* **Kalshi 15m `floor_strike` Auto-Sync & Manual Override Lock:** Automatically pulls each quarter-hour contract's official `floor_strike` from Kalshi's public markets API (`KXBTC15M`, `KXETH15M`, `KXSOL15M`, `KXXRP15M`, `KXDOGE15M`) with seamless fallback to Coinbase's 15m open (`COINBASE PROXY`), while protecting any custom strike you type (`MANUAL LOCK`) until you click **Auto-Sync**.
* **Auto-Calibrated Realized Volatility ($\sigma$) Across All Coins:** Continuously computes trailing **1-hour (1m bars)** and **24-hour (5m bars)** annualized log-return volatility (`60% 1h + 40% 24h` regime blend) independently for BTC, ETH, SOL, XRP, and DOGE—automatically widening or tightening each asset's $1\sigma$ trajectory cone and Safe Buffer, with an **`AUTO / MANUAL`** toggle for instant slider overrides.
* **Basis-Point Scaled Safe Buffer ($0.75\sigma + \text{bps}$):** Scales required strike separation dynamically across different asset price levels using $0.75\sigma$ plus `2–4 bps` of index-spread padding (`2 bps` for BTC/ETH, `3 bps` for SOL/XRP, `4 bps` for DOGE).
* **4-Interval Multi-Checkpoint Locks (`T-10:00`, `T-05:00`, `T-03:00`, `T-02:00`):** Snapshots directional calls (`BUY UP` / `BUY DOWN`), locked CDNA index values, fair binary probabilities, and maximum `$10.00`-contract limit bids across four checkpoints per window, flagging tight-buffer calls as `SKIPPED` when **Safe Buffer Only** is enabled.
* **Autonomous Recommendation Tracker & Equity Curve:**
  * Reconstructs and grades completed 15-minute windows across **Today**, **Yesterday**, **This Week**, and **This Month** for any individual coin or **All 5 Coins** combined.
  * **6 KPI Cards:** **Window Hit Rate**, **Current Streak**, **Best Win Streak**, **Cumulative Net Edge** (`$10.00` payout scale), **Directional Accuracy (`UP` vs. `DOWN`)**, and **Active Call**.
  * **Dual-Mode Performance Chart:** Toggle between the **Cumulative P&L Equity Curve** (window-by-window running dollar balance with peak drawdown tracking) and **Gross Won vs. Amount Lost** by historical range.

---

## Quick Start & Publishing on GitHub Pages

This project has **no build step, no bundler, and no server dependencies**—everything lives inside a single self-contained HTML file (`btc_15m_predictor.html`).

### 1. Run Locally
Open `btc_15m_predictor.html` directly in any modern desktop or mobile browser, or serve it locally:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080/btc_15m_predictor.html`.

### 2. Publish Live on GitHub Pages
1. Create a new public or private repository on GitHub (for example, `cdna-15m-predictor`).
2. Upload `btc_15m_predictor.html` and `README.md` to the root of your repository.
   * *Optional:* Rename `btc_15m_predictor.html` to `index.html` if you want the terminal to load at your root GitHub Pages URL (`https://<username>.github.io/<repo>/`).
3. In your GitHub repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, choose your `main` branch and `/ (root)` folder, and click **Save**.
5. Within ~60 seconds, your live 24/7 prediction terminal will be accessible from desktop or mobile at your GitHub Pages URL.

---

## Supported Assets & Contract Parameters

| Asset | Coinbase Feed | Kalshi 15m Series | Price Precision | Spread Padding | Default Baseline $\sigma$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BTC** | `BTC-USD` | `KXBTC15M` | `2` decimals (`$0.01`) | `2.0 bps` | `48%` |
| **ETH** | `ETH-USD` | `KXETH15M` | `2` decimals (`$0.01`) | `2.0 bps` | `62%` |
| **SOL** | `SOL-USD` | `KXSOL15M` | `2` decimals (`$0.01`) | `3.0 bps` | `78%` |
| **XRP** | `XRP-USD` | `KXXRP15M` | `4` decimals (`$0.0001`) | `3.0 bps` | `74%` |
| **DOGE** | `DOGE-USD` | `KXDOGE15M` | `5` decimals (`$0.00001`) | `4.0 bps` | `85%` |

---

## Public Data Feeds Used

* **Coinbase Exchange WebSocket (`wss://ws-feed.exchange.coinbase.com`):** Real-time `ticker` and `heartbeat` streams for all five `*-USD` pairs.
* **Coinbase Exchange REST API (`https://api.exchange.coinbase.com/products/{PAIR}/candles`):** 1-minute (`granularity=60`) and 5-minute (`granularity=300`) historical OHLC bars for realized volatility calibration and 24/7 window reconstruction.
* **Kalshi Public Markets API (`https://api.elections.kalshi.com/trade-api/v2/markets`):** Unauthenticated lookup of active 15-minute `floor_strike` target levels.

---

## Disclaimer

This software is provided strictly for **educational, analytical, and informational purposes**. It does not constitute financial, investment, or trading advice. Binary event contracts carry substantial risk of loss—never trade with capital you cannot afford to lose.