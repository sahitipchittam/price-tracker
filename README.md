# 📊 Price Tracker

A sleek, real-time price tracker for **Bitcoin (BTC)** and **ADI (Analog Devices)** stock — built with HTML, CSS, and vanilla JavaScript. Just open the file in your browser and start tracking. No installs, no dependencies.

## Features

### ₿ Bitcoin (BTC)
- **Real-time price** via the free [CoinGecko API](https://www.coingecko.com/en/api) — no API key needed
- **24-hour change** with directional indicators (▲/▼)
- **Market cap** display in compact format
- **Mini sparkline chart** showing price history over time

### 📈 ADI Stock (Analog Devices, NASDAQ)
- **Real-time price** via [Alpha Vantage](https://www.alphavantage.co/) — free API key available
- **Price change** with dollar and percentage display
- **Trading volume** and **day range** (low–high)
- **Mini sparkline chart** showing price history over time
- **Works with demo key** out of the box (rate-limited); enter your own free API key for better reliability

### 🎨 Polished UI
- **Dark theme** with animated background grid
- **Flash animations** when prices change
- **Auto-refresh** at configurable intervals (15s, 30s, 60s, or manual)
- **Responsive design** — works on desktop and mobile
- **API key management** — save your Alpha Vantage key in localStorage

## Getting Started

1. Clone this repo:
   ```bash
   git clone https://github.com/sahitipchittam/price-tracker.git
   ```
2. Open `price-tracker.html` in your browser.
3. Track prices!

### Getting a free Alpha Vantage API key

1. Go to [alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key)
2. Enter your email — you'll instantly receive a free API key
3. In the app, click **⚙ API Key Settings** and paste your key
4. Your key is saved in your browser's localStorage

> The app works with the **demo key** for ADI, but it's rate-limited (5 requests/minute). A free personal key gives you 25 requests/day.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `R` | Refresh prices now |

## Tech Stack

- HTML5 Canvas for sparkline charts
- CSS Grid & Flexbox for layout
- Vanilla JavaScript (ES6+) with async/await
- CoinGecko REST API (Bitcoin)
- Alpha Vantage REST API (ADI stock)

## License

This is a hobby project — feel free to fork, tweak, and track your own assets.
