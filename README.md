# PTALC AI TRADER — Version 1

A static GitHub Pages market-analysis dashboard.

## Deploy
1. Upload `index.html`, `README.md`, and `.nojekyll` to the root of your `ptalc-ai-trader` repository.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## Current capabilities
- Responsive dark dashboard.
- Candlestick chart using TradingView Lightweight Charts.
- Live public Binance spot candles for BTC, ETH, BNB, SOL and XRP.
- RSI, EMA and MACD calculations in the browser.
- Transparent rule-based directional assessment and session-only signal history.
- Simple scanner for the supported crypto pairs.

## Important limitations
- Pocket Option, Quotex and IQ Option are selectable as platform labels, but their broker-specific feeds are NOT connected.
- Pocket Option OTC prices are not the same as Binance or ordinary FX prices. Do not use Binance reference candles as an OTC trading signal.
- This is not a trained AI model and its directional score is not a win probability.
- It does not place trades, request broker logins, or store account credentials.
- Public Binance endpoints and third-party CDN availability may vary. No API key is embedded in this static site.
- A production service should add backtesting, out-of-sample validation, fees/spread modelling, data-quality checks, rate-limit handling and a secure backend if authenticated data is needed.

## Technology
- HTML, CSS and JavaScript
- TradingView Lightweight Charts (CDN)
- Binance public market-data REST endpoint
