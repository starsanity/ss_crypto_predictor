# Crypto Prediction Analyst (v1.2)

A zero-backend, single-file quantitative analytics terminal and 24/7 settlement tracker for **5-minute (`5M`)** and **15-minute (`15M`)** binary crypto event contracts across **BTC, ETH, SOL, XRP, and DOGE**.

Built to model **Crypto.com | Derivatives North America (CDNA)** trimmed-midpoint settlement mechanics alongside **Kalshi** and prediction-venue event contracts (`$10.00` payout scale), the application runs 100% client-side in your browser and is ready for immediate hosting on **GitHub Pages**.

---

## Key Features (v1.2)

* **Dual-Horizon Switcher (`5M` Default & `15M` Markets):** Opens directly into **5-minute (`5M`)** contracts (`:00 / :05 / :10 ... :55` — 288 windows/day per coin) with one-click switching to **15-minute (`15M`)** contracts (`:00 / :15 / :30 / :45` — 96 windows/day per coin). Active window locks, custom strikes, and historical audits remain isolated per horizon.
* **5-Asset Simultaneous Live Streaming (`BTC`, `ETH`, `SOL`, `XRP`, `DOGE`):** Subscribes simultaneously to Coinbase Exchange WebSocket (`ticker` + `heartbeat` channels with a `3.2s` watchdog reconnect, `150ms` throttled `requestAnimationFrame` rendering, and live latency dot) backed by active-coin-first REST fallback, formatted to each asset's exact precision (`2` decimals for BTC/ETH/SOL, `4` for XRP, `5` for DOGE).
* **CDNA Trimmed-Midpoint Proxy & Dynamic Safe Buffer:** Replicates CDNA's index calculation by sorting the rolling 25 bid/ask midpoints, trimming the top 20% (5 highest) and bottom 20% (5 lowest) quotes, and averaging the middle 15. Pairs live distance with a horizon-scaled `$0.75\sigma + 2\text{–}4\text{ bps}$` Safe Buffer and flags tight locks as `SKIPPED` inside the Checkpoint Locks card.
* **Kalshi `floor_strike` Auto-Sync & Manual Override Lock:** Automatically pulls each quarter-hour window's official target strike (`floor_strike`) from Kalshi's public markets API (`KXBTC15M`, `KXETH15M`, `KXSOL15M`, `KXXRP15M`, `KXDOGE15M`) in `15M` mode and captures live CDNA boundary opens in `5M` mode—while locking custom user-entered strikes (`MANUAL LOCK`) until you click **Auto-Sync**.
* **Auto-Calibrated Realized Volatility ($\sigma$):** Calculates trailing `1h` and `24h` realized volatility directly from Coinbase candle history (`75% 1h / 25% 24h` blend in `5M`, `60% 1h / 40% 24h` in `15M`), displays market regime pills (`CALM`, `NORMAL`, `ELEVATED`, `HIGH VOL`), and allows manual slider overrides at any time.
* **Multi-Interval Checkpoint Locks:**
  * **`5M` Schedule:** `T-03:00`, `T-02:00`, `T-01:15` (default primary lock), and `T-00:45`.
  * **`15M` Schedule:** `T-10:00`, `T-05:00`, `T-03:00` (default primary lock), and `T-02:00`.
* **24/7 Autonomous Recommendation Tracker & Equity Curve:** Reconstructs and grades completed windows across **Today**, **Yesterday**, **This Week**, and **This Month** (per coin or across **All 5 Coins** combined) on a `$10.00`-contract payout scale—featuring 6 dedicated KPI cards (**Window Hit Rate**, **Current Streak**, **Best Win Streak**, **Cumulative Net Edge**, **Directional Accuracy**, and **Active Window Call**) plus a toggleable **Cumulative P&L Equity Curve** and **Gross Won vs. Amount Lost** chart.

---

## Deploying to GitHub Pages

Because this project uses a self-contained single-file architecture with zero build steps or API keys required, you can host it for free on GitHub Pages in under two minutes:

1. **Create a GitHub Repository:**
   * Sign in to [GitHub](https://github.com) and create a new public repository (for example, `crypto-prediction-analyst`).
2. **Rename the HTML File to `index.html`:**
   * Rename `btc_15m_predictor.html` to `index.html` so GitHub Pages serves the terminal automatically at your repository's root URL.
3. **Upload Files to Your Repository:**
   * Click **Add file → Upload files** in your repository, upload both `index.html` and `README.md`, and commit the changes to the `main` branch.
4. **Enable GitHub Pages:**
   * Go to **Settings → Pages** in your repository.
   * Under **Build and deployment → Source**, select **Deploy from a branch**.
   * Choose the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. **Launch Your Live Terminal:**
   * Wait ~30–60 seconds for GitHub Pages to finish building, then open `https://<your-username>.github.io/<your-repo-name>/` on desktop or mobile.

---

## Live Market Data Feeds

* **Coinbase Exchange Public WebSocket & REST API:** Streams real-time trades/quotes (`wss://ws-feed.exchange.coinbase.com`) and 1-minute / 5-minute historical candles (`https://api.exchange.coinbase.com/products/{PAIR}/candles`) for `BTC-USD`, `ETH-USD`, `SOL-USD`, `XRP-USD`, and `DOGE-USD`.
* **Kalshi Public Markets API:** Queries active 15-minute series (`https://api.elections.kalshi.com/trade-api/v2/markets`) to populate official `floor_strike` targets automatically.

---

## Disclaimer

*Crypto Prediction Analyst is provided strictly for educational, analytical, and informational purposes. It is not financial, investment, or trading advice. Binary event contracts carry substantial risk of loss—never trade with capital you cannot afford to lose.*