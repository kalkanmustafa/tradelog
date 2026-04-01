# 📒 TradeLog — Personal Trading Journal

A clean, single-file trading journal for tracking stocks, crypto, and forex trades — with P&L analytics, journaling, and CSV import. No installation, no backend, no dependencies.

> Built with Vanilla JS · Chart.js · CSS Variables · LocalStorage

![HTML](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?logo=chartdotjs&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- **Dashboard** — Net P&L, win rate, best/worst trade, and profit factor at a glance
- **Trade Log** — Full table of trades with filtering by asset type, direction, date range, and symbol search
- **Stats Tab** — Performance breakdown by asset, win/loss streaks, and risk/reward ratios
- **Journal** — Per-trade notes with tag filtering (psychology, strategy, review)
- **Dark / Light mode** — Persistent theme toggle with smooth transition
- **CSV Import** — Smart column detection supports exports from most brokers
- **Add Trade Modal** — Manual entry with auto P&L calculation from entry, exit, and size
- **Sortable columns** — Click any column header to sort ascending/descending
- **Zero dependencies** — One HTML file, works offline, no build step

---

## 🚀 Getting Started

No installation needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/tradelog.git
cd tradelog

# Open in browser
open index.html       # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

Or just **[Download the HTML file](./index.html)** and open it directly.

---

## 📥 CSV Import

TradeLog can import trade history from most broker exports. The importer auto-detects common column names:

| Field | Accepted column names |
|---|---|
| Date | `date`, `time`, `datetime`, `tradedate` |
| Symbol | `symbol`, `ticker`, `instrument`, `asset`, `pair` |
| Direction | `direction`, `side`, `action` |
| Entry | `entry`, `entryprice`, `buyprice`, `open` |
| Exit | `exit`, `exitprice`, `sellprice`, `close` |
| Size | `size`, `qty`, `quantity`, `contracts`, `shares` |
| P&L | `pnl`, `profit`, `gainloss`, `pl`, `net` |
| Notes | `notes`, `note`, `comment`, `description` |

Supports both **comma** and **tab** delimited files.

### Example CSV format

```csv
date,symbol,type,direction,entry,exit,size,pnl,notes
2025-01-15,AMD,Stock,Long,142.50,158.30,10,158.00,Breakout setup
2025-01-22,BTC,Crypto,Long,94200,98500,0.5,2150.00,Momentum play
2025-02-03,EUR/USD,Forex,Short,1.0850,1.0780,10000,70.00,Range fade
```

---

## 🖥️ Screenshots

### Dashboard
Displays key metrics: total P&L, win rate, profit factor, and equity curve.

### Trade Log
Filter by asset type (Stock / Crypto / Forex), direction (Long / Short), date range, and symbol. Click column headers to sort.

### Stats
Win/loss streaks, performance by asset class, and R:R ratio analysis.

### Journal
Notes for each trade with filterable tags: `Psychology`, `Strategy`, `Review`, `Mistake`, `Setup`.

---

## 🗂️ Project Structure

```
tradelog/
├── index.html      # Entire app — HTML, CSS, and JS in one file
├── README.md
├── .gitignore
└── sample.csv      # Example trade data for testing import
```

---

## 🛠️ Tech Decisions

| Choice | Reason |
|---|---|
| Single HTML file | Zero friction — share, download, or host anywhere instantly |
| Vanilla JS | No framework overhead for a focused tool |
| CSS custom properties | Clean dark/light theming without a preprocessor |
| Chart.js (CDN) | Lightweight charting with minimal setup |
| In-memory data | Keeps the app self-contained; CSV import handles persistence |

---

## 🔮 Potential Improvements

- [ ] LocalStorage persistence so trades survive page refresh
- [ ] Export trades back to CSV
- [ ] More chart types (equity curve, monthly P&L heatmap)
- [ ] Multi-account / multi-strategy filtering
- [ ] PWA support for mobile use

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

## 👤 Author

Built by **[Your Name]** — STEM graduate exploring Data Science and quantitative trading.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/YOUR_PROFILE)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/YOUR_USERNAME)
