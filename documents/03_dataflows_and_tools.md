# Stage 3: Dataflows, Vendors, & Market Tools Architecture

## 1. Data Vendor Abstraction Layer

TradingAgents separates data ingestion from agent logic through a unified data vendor interface (`tradingagents/dataflows/interface.py`).

### Data Vendor Categories & Fallbacks
Tools are organized into 6 distinct categories:

| Category | Description | Primary Vendors |
| :--- | :--- | :--- |
| **`core_stock_apis`** | OHLCV Stock Price data | `yfinance` (default), `alpha_vantage` |
| **`technical_indicators`** | Technical analysis calculations (MACD, RSI, SMA, EMA) | `yfinance` / `stockstats`, `alpha_vantage` |
| **`fundamental_data`** | Financial Statements (Balance Sheet, Income Statement, Cash Flow) | `yfinance` (default), `alpha_vantage` |
| **`news_data`** | Company News, Global News, Insider Transactions | `yfinance` (default), `alpha_vantage` |
| **`macro_data`** | Macroeconomic Indicators (Fed Interest Rates, Inflation, GDP) | `fred` (Federal Reserve Economic Data) |
| **`prediction_markets`** | Probability odds for geopolitical and financial events | `polymarket` |

---

## 2. Global Market & Crypto Ticker Resolution (`symbol_utils.py`)

TradingAgents supports global stock exchanges and cryptocurrencies using YFinance exchange suffixes:

- **US Equity**: `AAPL`, `NVDA`, `MSFT`, `SPY`
- **India Equity**: `RELIANCE.NS` (NSE), `TATASTEEL.BO` (BSE)
- **Hong Kong**: `0700.HK` (Tencent)
- **Tokyo**: `7203.T` (Toyota)
- **London**: `AZN.L` (AstraZeneca)
- **Crypto**: `BTC-USD`, `ETH-USD`, `SOL-USD`

### Benchmark Auto-Detection
During final reflection and decision evaluation, the framework compares performance against regional market benchmarks using `benchmark_map` in `default_config.py`:
- `.NS` / `.BO` $\rightarrow$ Nifty 50 (`^NSEI`) / Sensex (`^BSESN`)
- `.T` $\rightarrow$ Nikkei 225 (`^N225`)
- `.HK` $\rightarrow$ Hang Seng (`^HSI`)
- US Tickers $\rightarrow$ S&P 500 ETF (`SPY`)

---

## 3. Data Validation & Look-Ahead Protection

To ensure research validity and backtesting fidelity:
1. **Look-Ahead Filtering**: Data queries are strictly scoped up to `trade_date`. Future price points or post-date news headlines are stripped away.
2. **Graceful Degradation**: Optional context categories (e.g. `macro_data`, `prediction_markets`) degrade gracefully to sentinel messages if an API fails, preventing entire run crashes over secondary background context.
3. **Data Caching**: Ingested market data is cached in `~/.tradingagents/cache` to avoid duplicate rate-limit consumption during iterative agent debugging.
