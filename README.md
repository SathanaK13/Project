# HengSeng Sentiment Price Prediction Agent

A Python-based multi-exchange (`HKEX` & `KRX`) sentiment ingestion, feature-alignment, and `n+1` price prediction agent built for the **CrowdWisdomTrading AI Agents Developer** assessment.

## Architecture Overview

1. **Multi-Source Social Ingestion (Apify)**
   - Covers **5 assets on HKEX** (`0700.HK`, `9988.HK`, `0005.HK`, `3690.HK`, `1299.HK`) and **5 assets on KRX** (`005930.KS`, `000660.KS`, `035420.KS`, `035720.KS`, `005380.KS`) over a **10-day lookback window** using ticker, cashtag, and keyword queries.
   - **2 distinct social sources per exchange**:
     - **HKEX**: `LIHKG` (`apify/playwright-scraper`) + `AAStocks` (`apify/cheerio-scraper`) *(optional Telegram/Futu adapters included)*
     - **KRX**: `Naver Finance 종목토론실` (`apify/cheerio-scraper`) + `Daum Finance Forums` (`apify/playwright-scraper`) *(optional Telegram adapter included)*
   - Normalizes post timestamps to **UTC**, extracting post text, likes, reposts, views, and author follower counts.

2. **News Sentiment Ingestion (Exa.com)**
   - Uses `exa-py` (`search_and_contents` with `category="news"`, `start_published_date`, and highlights) to pull recent financial news per ticker and score institutional/news sentiment.

3. **UTC Alignment, Multilingual NLP & Creative Alpha Features**
   - Strictly aligns social posts and Exa articles to exchange close timestamps in UTC (`(bar_{t-1}, bar_t]`) to prevent look-ahead leakage.
   - Scores English, Traditional Chinese/Cantonese (`HKEX`), and Korean (`KRX`) financial terminology.
   - Computes:
     - **Engagement & Follower-Weighted Sentiment** (`log1p(likes + 2*reposts + 0.05*views) * (1 + 0.25*log1p(followers))`)
     - **Retail vs. News Divergence Index** (`social_weighted - news_sentiment`)
     - **Mention Velocity Z-Score** (24h buzz vs. 10-day baseline)
     - **Sentiment Regime Classification** (`Bullish Accumulation`, `Euphoria / Buzz Spike`, `Retail-News Divergence`, `Bearish Distribution`, `Panic / Capitulation`, `Consolidation / Neutral`)
     - **Dynamic Support & Resistance Levels** (`S2`, `S1`, `Pivot`, `R1`, `R2`, 20-day swing high/low, `RSI(14)`, `ATR(14)`, annualized volatility)
     - **Volatility-Targeted Position Sizing & Risk/Reward Ratio**

4. **Rigorous Out-of-Sample Walk-Forward Validation & `n+1` Verification**
   - Trains 3 candidate models (`Ridge_L2`, `HistGBR`, `RandomForest`) using an **expanding-window walk-forward split** and benchmarks against a **Naive Random-Walk baseline**.
   - Reports OOS `RMSE`, `MAE`, `MAPE`, `Directional Accuracy (%)`, `Spearman IC`, and `OOS Strategy Return vs. Buy & Hold`.
   - Logs live `n+1` forecasts to `data/prediction_ledger.jsonl` so `verify` can check realized `n+1` closes automatically after market close.

5. **Visual & Structured Reporting**
   - Generates a dark-mode interactive dashboard (`reports/hengseng_sentiment_report.html`) sorted per exchange by **social mentions, composite sentiment score, and direction**, plus high-DPI PNG charts (`reports/charts/`), Markdown (`reports/report.md`), CSV, and JSON outputs.

---

## Setup & Usage

### 1. Create Environment & Install Dependencies
```bash
python -m venv .venv
# Windows:
.\.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .
```

### 2. Configure API Keys (`.env`)
Copy `.env.example` to `.env` and add your credentials:
```env
APIFY_TOKEN=apify_api_...
EXA_API_KEY=...
```

### 3. Run the Pipeline
```bash
# Auto mode: runs live Apify + Exa + yfinance if keys are set, otherwise demo mode
python scripts/run_pipeline.py run --mode auto

# Explicit live run (requires APIFY_TOKEN and EXA_API_KEY)
python scripts/run_pipeline.py run --mode live

# Offline / reproducible demo run (or hybrid with live yfinance prices)
python scripts/run_pipeline.py run --mode demo
python scripts/run_pipeline.py run --mode demo --use-live-prices
```

### 4. Check Realized `n+1` Results
After the next trading session closes:
```bash
python scripts/run_pipeline.py verify
```

### 5. Run Tests
```bash
pytest -v
```

---

## Apify Actor IDs Used
| Exchange | Source | Default Apify Actor ID |
|---|---|---|
| HKEX | LIHKG Finance | `apify/playwright-scraper` |
| HKEX | AAStocks Discussion | `apify/cheerio-scraper` |
| KRX | Naver Finance 종목토론실 | `apify/cheerio-scraper` |
| KRX | Daum Finance Forums | `apify/playwright-scraper` |
| Optional | Telegram Public Channels | `apify/cheerio-scraper` |
