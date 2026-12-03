# Crypto Prediction Analyst (v1.0)

**CDNA-15M Quantitative Prediction & Settlement Terminal** — A zero-backend, real-time web application built to analyze, track, and audit 15-minute binary Bitcoin (`BTC/USD`) prediction market contracts settled via **Crypto.com | Derivatives North America (CDNA)**.

---

## Key Features

* **Real-Time Coinbase `BTC/USD` Streaming:** Connects directly to Coinbase's public WebSocket feed (`wss://ws-feed.exchange.coinbase.com`) for sub-second trade and best-bid/ask midpoint updates, backed by an automatic uncached REST fallback.
* **CDNA Trimmed-Midpoint Index Engine:** Models CDNA's index calculation methodology by maintaining a rolling 25-quote bid/ask midpoint buffer, trimming the top 20% and bottom 20% outliers, and averaging the middle 60% in real time.
* **Dynamic Volatility-Scaled Safe Buffer ($0.75\sigma + \$10$):** Continuously calculates the minimum dollar separation from the strike needed to absorb remaining price volatility ($0.75\sigma$) plus exchange-to-index spread padding ($\$10$ standard, scaling down proportionally inside CDNA's final 25-second zone).
* **CDNA-Adjusted Binary Probability & Trajectory Chart:** Computes fair `UP (YES)` and `DOWN (NO)` settlement probabilities with variance compression inside the final 25 seconds, rendered alongside a live 15-minute trajectory chart and $1\sigma$ volatility cone.
* **Multi-Interval Checkpoint Locks (`T-05:00`, `T-03:00`, `T-02:00`):** Displays a live side-by-side checkpoint table that automatically snapshots the locked call (`UP` / `DOWN`), CDNA index value, fair probability, and maximum limit bid at 5 minutes, 3 minutes, and 2 minutes remaining.
* **24/7 Zero-Backend Autonomous Recommendation Tracker:**
  * Works even when your browser tab was closed—reconstructing and grading past 15-minute windows (`HIT` / `MISS`) from official Coinbase historical candles whenever you open the page.
  * Supports calendar timeframe filtering across **Today**, **Yesterday**, **This Week**, and **This Month**.
  * Includes a **Safe Buffer Only** toggle to automatically skip coin-flip entries that fail the dynamic $0.75\sigma + \$10$ cushion at lock time.
* **Interactive Stress-Test & Simulation Controls:** Test how probabilities and buffers react to sudden market moves (`+$45 Spike`, `-$45 Drop`), jump directly to `T-03:05` (`Jump to Final 3m`), or adjust implied annual volatility ($\sigma$).

---

## Deploying to GitHub Pages

This application is self-contained in a single HTML file with no build step, server, or API keys required.

1. **Create a GitHub Repository:**
   * Go to [GitHub](https://github.com) and create a new repository (e.g., `crypto-prediction-analyst`).
2. **Rename & Upload the File:**
   * Rename `btc_15m_predictor.html` to **`index.html`**.
   * Upload `index.html` and this `README.md` to the root of your repository (via the GitHub web uploader or `git push`).
3. **Enable GitHub Pages:**
   * Open your repository on GitHub and navigate to **Settings** $\rightarrow$ **Pages**.
   * Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   * Select your **`main`** branch and **`/ (root)`** folder, then click **Save**.
4. **Launch:**
   * Wait ~30–60 seconds for GitHub Pages to build, then open your live URL at `https://<your-username>.github.io/<your-repo-name>/`.

---

## How the Model & Guardrails Work

| Component | Methodology |
| :--- | :--- |
| **Window Schedule** | Synchronizes automatically to standard 15-minute clock intervals (`:00`, `:15`, `:30`, `:45`), capturing the opening strike at window start. |
| **CDNA Index Proxy** | Rolling 25-quote bid/ask midpoint buffer with 20% top/bottom outlier trimming (middle 15 quotes averaged). |
| **Safe Buffer ($0.75\sigma + \$10$)** | Flags windows as `SAFE BUFFER` or `TIGHT BUFFER` based on remaining time, implied volatility ($\sigma$), and index basis padding. |
| **Checkpoint Locks** | Automatically freezes directional calls at `T-05:00`, `T-03:00` (primary default), and `T-02:00`, with customizable primary lock timing in the Tracker tab. |

---

## Tech Stack

* **Frontend:** Vanilla HTML5, ES6+ JavaScript, HTML5 Canvas (2D high-DPI rendering)
* **Styling:** Tailwind CSS (CDN) & JetBrains Mono / Inter typography
* **Market Data:** Public Coinbase Exchange WebSocket & REST Market Data APIs

---

## Disclaimer

*Crypto Prediction Analyst is provided strictly for educational, analytical, and informational purposes. It is not financial, investment, or trading advice. Binary event contracts carry substantial risk of loss—never trade with capital you cannot afford to lose.*