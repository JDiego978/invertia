# InvertIA 📈

> AI-powered investment analyzer with 3 independent agents, real-time market data, and quantitative models.

**Live demo:** _deploy your own (see setup below)_

---

## What it does

InvertIA analyzes investment opportunities by combining real market data with three independent AI agents — each with a different bias — that argue and reach a consensus before generating a recommendation.

| Agent | Focus |
|-------|-------|
| **RISK** | VaR, volatility, debt/equity, max drawdown, put/call ratio |
| **RETURN** | Sharpe ratio, ROE, FCF, RSI momentum, MACD trend, backtest signal |
| **REGIME** | Inflation, Fed rate, Fear & Greed, FinBERT news sentiment, insider activity, economic cycle |

The system resolves conflicts between agents and flags when signals contradict each other (e.g. bullish RSI but insiders selling).

---

## Tech Stack

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square)

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_(Llama_3.3_70B)-F55036?style=flat-square)

**Data Sources**

| Source | Data |
|--------|------|
| Yahoo Finance (yfinance) | Stock prices, volume, technicals |
| Finnhub | Fundamentals, insider transactions |
| FRED (Federal Reserve) | Macro: inflation, interest rates |
| CoinGecko | Crypto prices |
| Reddit (PRAW) | Retail sentiment |
| Google Trends | Search interest |

**ML Models**

- **FinBERT** — Financial sentiment classification on news headlines
- **vectorbt** — Backtesting framework for validating signals
- **pandas-ta** — Technical indicators (RSI, MACD, Bollinger Bands)

---

## Features

- **Fast mode** — 3 opportunities analyzed in ~15s using Llama 3.3 70B via Groq
- **Deep mode** — 5 opportunities with Claude's web search for latest news
- **Multi-country** — Configurable by country, currency, and risk profile
- **Portfolio manager** — Track holdings, simulate returns, calculate Kelly criterion
- **History** — All past analyses stored locally via IndexedDB (no account needed)
- **Learning guide** — Built-in glossary and educational content
- **Precision tracker** — Record your own prediction accuracy over time
- **PWA** — Works offline after first load
- **Runs without backend** — Falls back to Claude-only mode if Python backend is down

---

## Architecture

```
┌─────────────────────────────────────┐
│           Next.js Frontend          │
│  /page (form) → /resultados → ...   │
└──────────────┬──────────────────────┘
               │ POST /api/analizar
┌──────────────▼──────────────────────┐
│         Next.js API Route           │
│   fetches Python data engine →      │
│   calls Claude/Groq with real data  │
└──────┬──────────────────────────────┘
       │
┌──────▼────────┐    ┌──────────────────────────────┐
│ FastAPI (Py)  │    │  External APIs               │
│ data_engine   ├───►│  Finnhub · FRED · yfinance   │
│               │    │  Reddit · CoinGecko · Trends │
└───────────────┘    └──────────────────────────────┘
```

---

## Setup

### Requirements
- Node.js 18+
- Python 3.10+

### 1. Clone and install

```bash
git clone https://github.com/JDiego978/invertia.git
cd invertia
npm install
cd services && pip install -r requirements.txt && cd ..
```

> **First run:** FinBERT downloads ~440MB automatically. One-time only.

### 2. Configure API keys

Create `.env.local` in the root:

```env
ANTHROPIC_API_KEY=sk-ant-...       # Required — anthropic.com
GROQ_API_KEY=gsk_...               # Required — console.groq.com (free)

# Optional — app works without these, uses estimates instead
FINNHUB_API_KEY=...                # finnhub.io → free tier
FRED_API_KEY=...                   # fred.stlouisfed.org → free
COINGECKO_API_KEY=...              # coingecko.com → demo key (free)
REDDIT_CLIENT_ID=...               # reddit.com/prefs/apps → "script" app
REDDIT_CLIENT_SECRET=...
EXCHANGE_RATE_API_KEY=...          # exchangerate-api.com → free (1500/month)
```

### 3. Run

```bash
# Terminal 1 — Python backend
uvicorn services.data_engine:app --reload --port 8000

# Terminal 2 — Next.js frontend
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### Deploy (backend on Render, frontend on Vercel)

The repo includes `render.yaml` for the Python backend. Set env vars in both platforms' dashboards — never commit them.

---

## Disclaimer

⚠️ InvertIA uses real market data and AI models for **informational purposes only**. Documented accuracy: ~65–75%. **This is not financial advice.** Always consult a certified advisor before investing.

---

## Author

**Juan Diego Valverde** · [LinkedIn](https://linkedin.com/in/juandiego-valverde) · [GitHub](https://github.com/JDiego978)
