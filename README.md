# ARROW — Indian Stock Research PWA

## What is included
- Responsive web app that can be added to an Android home screen.
- TradingView chart embed for NSE symbols and selectable intervals.
- Device-local watchlist.
- Educational moving-average/RSI checklist (not a predictive AI model).
- Position-size risk calculator.
- Basic offline app shell.

## Run locally
Open `index.html` in a modern browser. For install/offline support, serve the folder over HTTPS or localhost (service workers do not run from ordinary `file://` URLs).

## Publish free
1. Create a GitHub account and a new public repository named `arrow-stock-app`.
2. Upload all files in this folder.
3. In repository Settings → Pages, choose Deploy from a branch → `main` → `/ (root)`.
4. Open the published HTTPS URL on Android Chrome → menu → Add to Home screen / Install app.

## Data and limitations
Charts are embedded from TradingView. Data availability, exchange coverage and delay are controlled by the provider. This prototype does not scrape NSE/BSE, does not contain an independent quote feed, does not store API keys, and does not execute trades.
The technical checklist uses values entered by the user; it is not machine learning and has no validated predictive accuracy.

## Next development step
Choose a broker/data source you already have access to. Some broker APIs require an eligible trading account and their own credentials. Keep secrets on a backend, never in browser JavaScript. Add historical candles, transaction costs, backtesting, walk-forward validation and audit logs before treating any signal as useful.


## Stage 2 — Free-data path
The app includes a local CSV import for historical OHLCV analysis. It calculates basic descriptive indicators in the browser. It does not connect to Groww's API because Groww's official Trading API currently requires a paid subscription (listed at ₹499/month plus taxes). TradingView remains an embedded chart source; it is not a guaranteed free machine-readable market-data API.
