# ARROW — Stage 3 All-NSE Historical Scanner (Free)

ARROW is a browser-based research prototype. This stage adds a multi-stock historical CSV scanner. It does not connect to Groww, place orders, or provide guaranteed predictions.

## What's included
- Responsive installable PWA dashboard and TradingView chart embed.
- Local watchlist and position-risk calculator.
- Single-stock OHLCV CSV analysis (SMA20, SMA50, RSI).
- Multi-stock scanner: import one combined CSV with a `symbol` column, or select multiple per-stock CSV files whose filenames identify the symbols.
- Technical flags: moving-average alignment, RSI, relative volume, and 20-candle breakout/breakdown checks.
- All processing runs in the browser. CSV files are not uploaded to a server by this app.

## Multi-stock CSV format
Preferred combined CSV header:

`symbol,date,open,high,low,close,volume`

Example rows:

`RELIANCE,2026-01-01,1200,1220,1190,1215,123456`

`TCS,2026-01-01,3200,3220,3180,3210,45678`

You can also select multiple individual files such as `RELIANCE.csv`, `TCS.csv`, etc. Each should have `date,open,high,low,close,volume` headers. Use daily candles for swing/long-term research. For intraday research, provide intraday candle CSVs instead; the scanner does not automatically convert timeframes.

## Important data limitations
- The scanner covers only symbols represented in the imported files. It does not download the full NSE universe or fetch live quotes.
- To scan all NSE-listed stocks, obtain complete, current, legally usable historical data for the desired NSE universe and import it. Data availability and formats depend on the source.
- Prefer at least 50 chronological candles per symbol. Use consistent date formats (ISO `YYYY-MM-DD` is recommended) and check for duplicates, missing rows, splits, bonuses and other corporate actions.
- Technical flags are educational research indicators, not forecasts, recommendations or validated probabilities. The scanner is not a trained AI model and does not calculate company fundamentals.
- Volume ratio compares the latest volume with the average of the last up to 20 rows (including the latest).
- No backtest is included in this stage; backtesting with realistic fees, taxes, slippage and out-of-sample validation remains a later stage.

## Publish update on GitHub Pages
1. Open your GitHub repository `ARROW`.
2. Choose **Add file → Upload files**.
3. Upload the contents of the `arrow_stock_app` folder (the files themselves, including the updated `index.html` and this README), replacing existing files if prompted.
4. Commit changes to `main`.
5. Wait for GitHub Pages to redeploy, then refresh `https://g8208785-rgb.github.io/ARROW/`.

## Install/update on Android
Open the published HTTPS site in Chrome. If already installed, open the app and refresh after deployment. If the new scanner does not appear, close ARROW fully, open Chrome and reload the site. You may need to clear the site's cached data only if it still shows the old version.

## Disclaimer
ARROW is a personal research prototype, not a SEBI-registered investment adviser. It does not provide personalized investment advice or execute trades. Verify data independently and consider brokerage, taxes, liquidity, slippage, gaps and risk before making any investment decision.
