> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

## **BBD — Bullish or Bearish 1-Panel Dashboard**

Check current stock market sentiment.  
Built with AI.

## Workflow

```
Yahoo Finance
    ↓  fetchYahoo / normalizeChart
server.js  GET /api/quote/:symbol
    ↓  fetchYahooChart → fetchLocalQuote
app.jsx  loadData() → React state
    ↓  analyze(bars)
indicators.js  → latest values + enriched bars
    ↓  contextFrom → getSignal / combineSignals
signals.js  → score + label + reasons
    ↓
StockCard (numbers + signal)
PriceChart (candles / bands / RSI / MACD)
MarketBreadth tiles
```

## Stock Watchlist

Edit the stock symbols in `public/breadth-stocks.txt`; you can check up to 11 stocks.

## Start the Server

```
npm install
PORT=3000 HOST=0.0.0.0 npm start --loglevel verbose
```

## Build Executable

```
npm run build
npx pkg . --targets node18-win-x64 --out-path dist
```

## Command-Line Tools with Zero Dependencies
- Check market momentum
- Draw a candlestick chart

```
node candlestick.js intc

node momentums.mjs
```
<img width="1244" height="777" alt="image" src="https://github.com/user-attachments/assets/7d372dce-b8fd-4dc3-8672-eadffc6c247a" />

<img width="617" height="1254" alt="image" src="https://github.com/user-attachments/assets/410f6831-0f35-42d9-9049-844b3c693d26" />

<img width="1093" height="1363" alt="image" src="https://github.com/user-attachments/assets/3942cdd9-2610-4bdc-a26d-9a9e3539ef53" />

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
