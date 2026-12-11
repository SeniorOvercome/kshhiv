> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

![FastTrade AI: market data, model signals, and candlestick chart](assets/fasttrade-banner.png)

# FastTrade AI

FastTrade is a market research dashboard for exploring BUY, HOLD and SELL signals. Pick up to five tickers, inspect their charts and indicators, compare model preferences with a simple rule, and try paper trades in your browser.

This is a research project. Signals aren't guarantees, paper trades are simulated, and FastTrade doesn't place orders.

## How it works

```mermaid
flowchart LR
    A["🔎 Pick a market"] --> B["📊 Analyze data"]
    B --> C["🤖 Get a model signal"]
    C --> D["🛡️ Check risk · optional"]
    D --> E["📋 Review or paper trade"]

    classDef market fill:#e8f1ff,stroke:#7095c9,color:#17345a
    classDef signal fill:#e5f5ee,stroke:#6eaa8a,color:#164a33
    classDef risk fill:#fff4dc,stroke:#c69d54,color:#5a3a08
    classDef result fill:#f0ecfa,stroke:#9b8bbf,color:#39285c
    class A,B market
    class C signal
    class D risk
    class E result
```

You can enter portfolio values and limits to check a proposed trade. If any inputs are missing, you only get the model preference. The dashboard can load example inputs; these are not your account details or recommended limits. The rule comparison has not been validated, and model confidence is not the chance of profit.

Paper trades use the last completed close. For a buy, the dashboard suggests a quantity based on 10% of paper cash; for a sell, it uses 10% of shares held. You can change the quantity before confirming. The suggested quantity is not risk-checked. Your paper portfolio and optional saved history remain in the browser on this device. Stale data, synthetic samples, and reopened history cannot be paper traded. The Portfolio page shows realized and unrealized P&L, and history and simulated fills can be exported as CSV.

## Get started

Install Python 3.10+ and `uv`. Copy the environment file and add your TypeSafe key. If you want Alpaca data, also add your Alpaca credentials.

```powershell
Copy-Item .env.example .env
# Set TYPESAFE_API_KEY; for Alpaca also set ALPACA_API_KEY and ALPACA_SECRET_KEY
uv run ft
```

Open `http://127.0.0.1:8765/`. The dashboard uses Alpaca IEX by default and also supports Yahoo Finance. Jev is the default decision model; you can select other configured providers in the dashboard. Model requests, including the automatic SPY summary, may incur charges. Keep API keys in your environment or `.env`.

You can also run an analysis from the command line:

```powershell
uv run ft analyze NVDA --timeframe 5m
uv run ft analyze-batch AAPL MSFT NVDA --concurrency 3
```

Add `--source yahoo` to use Yahoo Finance. To run in containers, use `docker compose up --build -d`. The dashboard provides an API reference at `/docs`.

## Backtest snapshot

| Measure | FastTrade | SPY buy-and-hold |
| --- | ---: | ---: |
| Return, Jan–Jun 2026 | +6.60% | +9.35% |
| Return, Oct 2026 (Alpaca IEX) | +2.04% | −0.17% |
| Directional accuracy, Jan–Jun | 49.01% (199 of 406) | Not measured |
| Mean model request time, Jan–Jun | 862 ms | Not applicable |
| Estimated model cost, Jan–Jun | $0.0224 for 650 decisions | Not applicable |

These retrospective tests use stocks selected with hindsight and may include model lookahead, so they do not show a live edge. Accuracy does not include HOLD. The six-month test excludes trading costs; the October test includes simulated fees and slippage. Model cost uses a historical rate.

## Tests
Run `uv run pytest` for the Python suite and `node --test tests/chart.test.cjs` for chart calculations. The browser UI suite lives in `tests/ui.test.cjs` and requires Playwright and Chromium. Historical research replay tests also need the local, untracked `docs` folder.

Apache-2.0 license.


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
