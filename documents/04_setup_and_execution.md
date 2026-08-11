# Stage 4: Setup, Configuration, & Execution Guide

## 1. Installation & Environment Setup

TradingAgents can be executed locally on Windows, macOS, or Linux.

### Prerequisites
- Python 3.10, 3.11, or 3.12
- Git

### Installation Steps
```bash
# Navigate to the project root
cd E:\Akshay-projects\TradingAgents

# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate  # On Windows PowerShell

# Install dependencies in editable mode
pip install -e .
```

---

## 2. API Key & Provider Configuration

Copy `.env.example` to `.env` in the root folder `E:\Akshay-projects\TradingAgents`:

```bash
cp .env.example .env
```

### Option A: Using OpenAI / Gemini / Claude (Cloud LLM)
Set your chosen provider's key in `.env`:
```env
# Example for OpenAI
OPENAI_API_KEY="your-openai-api-key-here"

# Example for Google Gemini
GOOGLE_API_KEY="your-google-api-key-here"

# Example for Anthropic Claude
ANTHROPIC_API_KEY="your-anthropic-api-key-here"
```

### Option B: Using Ollama or Local Models (Zero Cost / Offline)
To run fully offline without any paid API keys:
1. Install [Ollama](https://ollama.ai/).
2. Pull your model: `ollama pull qwen2.5` or `ollama pull llama3.1`.
3. In `.env` or CLI:
   ```env
   TRADINGAGENTS_LLM_PROVIDER="ollama"
   OLLAMA_BASE_URL="http://localhost:11434/v1"
   ```

---

## 3. Running TradingAgents

### 1. Interactive CLI
Run the CLI using either entry point:
```bash
tradingagents          # Installed script
# OR
python -m cli.main     # Source module execution
```

The interactive CLI will prompt you to:
1. Select the ticker (e.g. `AAPL`, `RELIANCE.NS`, `BTC-USD`).
2. Select the analysis target date (e.g. `2026-08-01`).
3. Pick your LLM Provider (OpenAI, Gemini, Anthropic, Ollama, etc.).
4. Pick Quick-Think & Deep-Think Models.
5. Select Analysts (Market, Sentiment, News, Fundamentals).
6. Set Debate & Risk discussion rounds.

### 2. Programmatic Python Usage
You can also run TradingAgents programmatically in Python scripts:

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

# Custom configuration
config = DEFAULT_CONFIG.copy()
config["llm_provider"] = "openai"
config["quick_think_llm"] = "gpt-5.4-mini"
config["deep_think_llm"] = "gpt-5.5"

# Initialize graph
ta_graph = TradingAgentsGraph(config=config)

# Run analysis
final_state = ta_graph.propagate(
    company_of_interest="AAPL",
    trade_date="2026-08-01",
)

print("Final Trade Decision:\n", final_state.get("final_trade_decision"))
```
