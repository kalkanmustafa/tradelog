# TradeLog - Personal Trading Journal

A clean, single-file trading journal for tracking stocks, crypto, and forex trades with P&L analytics, journaling, and CSV import. No installation, no backend, no dependencies.

> Built with Vanilla JS, Chart.js, CSS variables, and LocalStorage

![HTML](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS3-Custom--Properties-1572B6?logo=css3&logoColor=white)

## Features

- Dashboard for net P&L, win rate, best/worst trade, and profit factor
- Full trade log with filtering by asset type, direction, date range, and symbol search
- Stats tab with performance breakdowns, streaks, and risk/reward ratios
- Journal notes with tag filtering for psychology, strategy, and review workflows
- Dark/light mode with persistent theme toggle
- CSV import with smart column detection for common broker exports
- Add-trade modal with automatic P&L calculation
- Sortable columns for quick trade review
- Single-file app that works offline with no build step

## Getting Started

No installation needed. Open `index.html` in a browser.

```bash
git clone https://github.com/kalkanmustafa/tradelog.git
cd tradelog
start index.html
```

Or download `index.html` and open it directly.

## CSV Import

TradeLog can import trade history from most broker exports. The importer auto-detects common column names:

| Expected | Accepted examples |
|---|---|
| Symbol | symbol, ticker |
| Asset type | type, asset, category |
| Direction | direction, side, action |
| Entry | entry, entry price, buy price |
| Exit | exit, exit price, sell price |
| Size | size, quantity, shares, contracts |
| P&L | pnl, p/l, profit, profit loss |
| Date | date, close date, exit date |
| Notes | notes, comment, journal |

## Project Structure

```text
tradelog/
  index.html   Entire app: HTML, CSS, and JavaScript in one file
  README.md
  .gitignore
  sample.csv   Example trade data for testing import
```

## Tech Decisions

| Choice | Reason |
|---|---|
| Single HTML file | Easy to share, download, or host anywhere |
| Vanilla JS | No framework overhead for a focused tool |
| CSS custom properties | Clean dark/light theming without a preprocessor |
| Chart.js CDN | Lightweight charting with minimal setup |

## Potential Improvements

- Export trades back to CSV
- Add monthly and strategy-based analytics
- Add screenshot attachments for trade review
- Add hosted GitHub Pages demo

## License

This project is open source under the MIT License.

## Author

Built by **Mustafa Kalkan**, STEM graduate exploring data science and quantitative trading.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/mustafa-kalkan-219406279/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/kalkanmustafa)
