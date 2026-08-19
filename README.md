# Linda FX

Desktop forex trading bot for **MetaTrader 5** — a multi-strategy engine that combines automated market analysis, live chart visualization, market scanning, autopilot monitoring, risk management, and backtesting in a single PyQt5 application.

> Portfolio / showcase repository: source code is not included.

Built and refined over more than a year and a half of continuous operation across varying market conditions.

## Technologies

- **Python 3.12**
- **PyQt5 + pyqtgraph** — desktop GUI with live interactive charts and multi-tab layout
- **MetaTrader 5 Python API** — live market data and order execution
- **scikit-learn** — machine learning and statistical utilities
- **statsmodels** — statistical analysis
- **NumPy / Pandas** — vectorized computation
- **SQLite** — trade journaling and virtual wallet
- **openpyxl** — backtest report export
- **requests** — Telegram notifications

## What makes it interesting

**Multi-strategy engine**
- Multiple independent price-structure analysis and trading models
- Adaptive market-structure detection and opportunity scoring
- Multiple configurable strategy modes with independent confidence scoring
- **Extensible strategy framework** — new strategies can be integrated without disturbing existing ones

**Live operation**
- Real-time chart rendering with detected market structures overlaid directly on the price chart
- Market radar that continuously scans a large set of FX pairs for opportunities
- Autopilot mode with background monitoring workers that track multiple instruments and wait for valid setups
- Configurable worker lifecycle, cooldown, concurrency, pause, resume, and manual intervention controls

**Trading & risk**
- Configurable position sizing and layered risk controls
- Exposure limits across related instruments and currencies
- Automated live position management
- Manual and assisted execution workflows from the desktop interface

**Backtesting & tracking**
- Integrated backtest engine with structured report export
- SQLite-backed trade journaling, virtual wallet, and dashboard statistics
- Automatic trade screenshot capture for win/loss review and post-analysis
- Historical trade records designed for later performance review and strategy evaluation

**Production-minded engineering**
- Thread-safe MT5 integration with caching and rate limiting
- Background workers designed to run independently from the GUI while keeping the interface responsive
- Persistent settings and structured logging
- Encrypted storage of the Telegram bot token

## Screenshots

| Main dashboard | Market radar |
|---|---|
| ![Main dashboard](screenshots/main.png) | ![Market radar](screenshots/radar.png) |

| Background workers | Levels & trends visualization |
|---|---|
| ![Background workers](screenshots/background_workers.png) | ![Levels and trends visualization](screenshots/levels_trends_accuracy.png) |

### Trade samples — Wins

| Win 1 | Win 2 | Win 3 |
|---|---|---|
| ![Win 1](screenshots/Win_1.png) | ![Win 2](screenshots/Win_2.png) | ![Win 3](screenshots/Win_3.png) |

| Win 4 | Win 5 | Win 6 |
|---|---|---|
| ![Win 4](screenshots/Win_4.png) | ![Win 5](screenshots/Win_5.png) | ![Win 6](screenshots/Win_6.png) |

### Trade samples — Losses

| Loss 1 | Loss 2 | Loss 3 |
|---|---|---|
| ![Loss 1](screenshots/Loss_1.png) | ![Loss 2](screenshots/Loss_2.png) | ![Loss 3](screenshots/Loss_3.png) |

## Backtest vs. Live Trading

Backtest results may differ materially from live trading results. Historical simulation cannot perfectly reproduce live execution — differences may arise from latency, liquidity, broker execution, and future market conditions.

The system has been operated and refined for more than a year and a half across varying market conditions. Historical and live results do not guarantee future performance.

## Disclaimer

Trading software involves risk. This repository is for demonstration purposes only and does not constitute financial advice.
