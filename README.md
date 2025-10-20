# AITradeGame – AI‑driven Crypto Trading Simulator

AITradeGame is a web‑based, paper‑trading platform that evaluates the trading capability of large language models (LLMs). It connects to public crypto market data, asks an LLM to generate buy/sell/hold decisions, executes those decisions in a simulated portfolio with leverage, and visualizes performance in a browser dashboard. No real funds are used.

You can add multiple “models” (e.g., OpenAI, DeepSeek, Claude via an OpenAI‑compatible API) and compare their performance over time. An online version is maintained at https://aitradegame.com/.


## Features

- Real‑time market data
  - Primary: Binance 24h ticker API
  - Fallback: CoinGecko prices/market data
- AI strategy via OpenAI‑compatible Chat Completions API
  - Structured prompt with market context and risk rules
  - JSON‑only decision format (buy_to_enter, sell_to_enter, close_position, hold)
- Portfolio simulation with leverage (long/short)
- Background auto‑trading loop (default: every 3 minutes)
- Persistent storage in SQLite (models, positions, trades, conversations, equity curve)
- Web dashboard (native JS + ECharts) for live monitoring
- Simple REST API (add/delete model, trigger a cycle, fetch portfolio/trades)


## Architecture

High‑level flow

1) Scheduler/loop triggers a trading cycle per model
2) Fetch market state (current prices + simple technical indicators)
3) Build prompt with account + portfolio context
4) Call LLM (OpenAI‑compatible) to get JSON decisions
5) Execute decisions in the simulated portfolio and record
6) Update charts/history via API consumed by the frontend

Modules and responsibilities

- app.py
  - Flask server and REST API endpoints
  - Background trading loop (auto_trading)
  - Initializes engines per configured model
- trading_engine.py
  - Orchestrates one trading cycle for a model
  - Applies AI decisions (buy/sell/close/hold), computes P&L, records account value
- ai_trader.py
  - Builds structured prompt and calls the LLM using the OpenAI Python SDK
  - Parses JSON returned by the model
- market_data.py
  - Gets live prices from Binance; falls back to CoinGecko
  - Computes simple indicators (SMA7/14, RSI14) from recent prices
- database.py
  - SQLite persistence for models, portfolios, trades, conversations, and account value history
- templates/, static/
  - Minimal dashboard UI (HTML/CSS/JS with ECharts)

Data flow (ASCII diagram)

Browser (HTML/JS/ECharts)
        ↕ REST (JSON)
Flask app (app.py)
  ├─ Trading loop (thread)
  │   ├─ MarketDataFetcher → Binance/CoinGecko
  │   ├─ AITrader → OpenAI‑compatible API
  │   ├─ TradingEngine → executes decisions
  │   └─ Database (SQLite)
  └─ API endpoints → serve portfolio/trades/conversations/leaderboard


## Quickstart (local)

Prerequisites
- Python 3.9+
- Internet access (for market data and LLM API calls)

Setup and run

```bash
# from repository root
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python app.py
```

On Windows

- Create a virtual environment with: `py -3 -m venv .venv`
- Activate: `.venv\Scripts\activate`
- Install dependencies: `pip install -r requirements.txt`
- Start: `python app.py`
- Alternatively, run the provided `run.bat`

First run output (example)

```
============================================================
AI Trading Platform
============================================================
[WARN] No trading models found
[INFO] Trading loop started
[INFO] Auto-trading enabled
============================================================
Server: http://localhost:5000
Press Ctrl+C to stop
============================================================
```

Open http://localhost:5000 in a browser. The UI text is primarily Simplified Chinese, but usage is straightforward:
- Click “添加模型” (Add Model) and fill in Name, API Key, API URL, Model name, and Initial capital.
- After adding at least one model, the loop will call the LLM every ~3 minutes and update positions and charts.


## Docker

Build and run

```bash
docker build -t aitradegame .
docker run --rm -p 5000:5000 aitradegame
```

Using docker‑compose

```bash
docker compose up -d
```

Note: docker-compose.yml sets DATABASE_PATH in the container and mounts ./data → /app/data, but the current code uses the default relative path 'trading_bot.db'. As a result, the DB file will be created at /app/trading_bot.db inside the container (not in /app/data). If you require persistence across container restarts, either mount the project root or adjust the code to read DATABASE_PATH (future improvement).


## Configuration

Configure models via the Web UI (or the API) with the following fields:
- name: Display name of the model (e.g., “GPT‑4”)
- api_key: Provider API key
- api_url: Base URL of OpenAI‑compatible endpoint (should include /v1, e.g., https://api.openai.com/v1)
- model_name: Model identifier (e.g., gpt‑4o‑mini, deepseek-chat, etc.)
- initial_capital: Starting balance for the paper account

Optional reference file: config.example.py lists tunables (intervals, coins, etc.) but these are not yet wired into runtime. Runtime behavior is currently determined in code (e.g., 180s loop interval, default coin set).


## API examples

Create a model

```bash
curl -X POST http://localhost:5000/api/models \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "GPT-4",
    "api_key": "sk-...",
    "api_url": "https://api.openai.com/v1",
    "model_name": "gpt-4o-mini",
    "initial_capital": 100000
  }'
```

Trigger one trading cycle manually (use the returned id from the previous step)

```bash
curl -X POST http://localhost:5000/api/models/1/execute
```

Inspect state

```bash
# current prices
curl http://localhost:5000/api/market/prices

# portfolio and equity history for model 1
curl http://localhost:5000/api/models/1/portfolio

# recent trades for model 1
curl http://localhost:5000/api/models/1/trades?limit=50

# recent AI outputs for model 1
curl http://localhost:5000/api/models/1/conversations?limit=20
```

LLM providers (examples)

- OpenAI: api_url=https://api.openai.com/v1, model_name=gpt‑4o‑mini (or other)
- DeepSeek: api_url=https://api.deepseek.com/v1, model_name=deepseek-chat
- Claude via OpenRouter: api_url=https://openrouter.ai/api/v1, model_name=anthropic/claude‑3‑…


## Example play session

1) Start the server and open the dashboard
2) Click “添加模型” and enter LLM credentials/config
3) Wait for the next cycle (~3 minutes) or call /api/models/<id>/execute
4) Watch positions, trades, and the equity curve update

No real orders are placed; this is a simulation for research/benchmarking.


## Dependencies and risks

Core dependencies (requirements.txt)
- Flask==3.0.0, Flask‑CORS==4.0.0
- requests==2.31.0
- openai>=1.0.0 (tested with 2.x)

External services
- Binance public API (may rate‑limit; 429s possible)
- CoinGecko public API (fallback)
- OpenAI‑compatible LLM endpoint (usage billed by provider)

Notable considerations
- Network access is required; if both Binance and CoinGecko fail, the system falls back to zeros for prices for that cycle.
- The trading loop runs every ~180 seconds per model; cost can accumulate depending on token usage.
- SQLite is used for simplicity; under high write concurrency you may see temporary “database is locked”.
- In docker‑compose, DATABASE_PATH is defined but not currently used by the code.


## Troubleshooting

- “No trading models found” in logs
  - Add at least one model via the UI or API. Without a model, the loop idles.
- LLM call errors (API connection failed/API error)
  - Verify api_url ends with /v1 (the client normalizes this); check key/permissions; confirm outbound network access.
- Market prices unavailable / frequent 429
  - Binance may throttle. The app falls back to CoinGecko automatically; transient zeros may appear.
- UI is empty / charts not moving
  - The equity chart updates after each cycle; without trades or with no models, there is nothing to plot yet.
- Port already in use
  - The app serves on port 5000 by default. Stop the other process or run in Docker with -p.


## FAQ

- Is this real trading? No. It’s a paper‑trading simulator for evaluation and education.
- Which coins are supported? BTC, ETH, SOL, BNB, XRP, DOGE by default.
- Can I compare multiple models? Yes. Add multiple model configs; the leaderboard API ranks them by return.
- Is the UI multilingual? The current UI labels are in Simplified Chinese.


## Contributing and License

- Contributions welcome. See CONTRIBUTING.md.
- License: MIT (see LICENSE).

