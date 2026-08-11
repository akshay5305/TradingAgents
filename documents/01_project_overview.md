# TradingAgents: High-Level Framework Overview & Architecture Guide

## 1. Executive Summary & Project Objectives

**TradingAgents** is a state-of-the-art multi-agent financial trading framework built on **LangGraph**. It models the decision-making pipeline of a real-world institutional trading firm. 

Rather than relying on a single large language model (LLM) to make trading decisions, TradingAgents distributes trading intelligence across specialized role-based agents:
- **Analyst Team** (Fundamentals, Technical/Market, News, Social Sentiment)
- **Researcher Team** (Bullish vs. Bearish Debaters & Research Manager)
- **Trader Agent** (Strategy Synthesizer & Execution Plan Creator)
- **Risk Management Team** (Aggressive, Conservative, Neutral Risk Analysts & Portfolio Manager)

This modular approach ensures that market data is processed empirically, critically debated from opposing perspectives, and evaluated against strict risk parameters before any trade is executed.

---

## 2. Framework Architecture & LangGraph Design

```
                     ┌──────────────────────────────────────────┐
                     │               START                      │
                     └────────────────────┬─────────────────────┘
                                          │
                                          ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                               1. ANALYST TEAM                                     │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌──────┐ │
│  │ Market Analyst   │───>│ Sentiment Analyst│───>│   News Analyst   │───>│ ...  │ │
│  └──────────────────┘    └──────────────────┘    └──────────────────┘    └──────┘ │
│           │                       │                       │                       │
│           ▼                       ▼                       ▼                       │
│     Tool Execution          Tool Execution          Tool Execution                │
│    & Message Pruning       & Message Pruning       & Message Pruning              │
└─────────────────────────────────────────┬─────────────────────────────────────────┘
                                          │ (Fills Analyst Reports into AgentState)
                                          ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                              2. RESEARCHER TEAM                                   │
│  ┌───────────────────────┐                    ┌───────────────────────┐           │
│  │    Bull Researcher    │ <────────────────> │    Bear Researcher    │           │
│  └───────────────────────┘                    └───────────────────────┘           │
│              \                                            /                       │
│               └─────────────────┐     ┌──────────────────┘                        │
│                                 ▼     ▼                                           │
│                       ┌───────────────────┐                                       │
│                       │ Research Manager  │ (Synthesizes Investment Plan)         │
│                       └─────────┬─────────┘                                       │
└─────────────────────────────────┼─────────────────────────────────────────────────┘
                                  │
                                  ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                              3. TRADER AGENT                                      │
│                       ┌───────────────────┐                                       │
│                       │   Trader Agent    │ (Formulates Execution Order)          │
│                       └─────────┬─────────┘                                       │
└─────────────────────────────────┼─────────────────────────────────────────────────┘
                                  │
                                  ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                           4. RISK MANAGEMENT TEAM                                 │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐             │
│  │ Aggressive Risk  │    │ Neutral Risk     │    │ Conservative Risk│             │
│  └────────┬─────────┘    └────────┬─────────┘    └────────┬─────────┘             │
│           │                       │                       │                       │
│           └───────────────────────┼───────────────────────┘                       │
│                                   ▼                                               │
│                       ┌───────────────────┐                                       │
│                       │ Portfolio Manager │ (Final Approval / Rejection)          │
│                       └─────────┬─────────┘                                       │
└─────────────────────────────────┼─────────────────────────────────────────────────┘
                                  │
                                  ▼
                     ┌──────────────────────────┐
                     │           END            │
                     └──────────────────────────┘
```

### Why LangGraph?
LangGraph was chosen over basic chain-of-thought or static agent frameworks for several key reasons:
1. **Stateful Graph Execution (`StateGraph`)**: Graph state (`AgentState`) is persisted centrally, allowing each agent to act as a pure function that consumes state, operates, and returns state updates.
2. **Cyclic Debates & Dynamic Routing**: Allows back-and-forth multi-turn debaters (Bull vs. Bear, Aggressive vs. Conservative) using conditional edges (`should_continue_debate`, `should_continue_risk_analysis`) with capped debate rounds (`max_debate_rounds`).
3. **Context Length Optimization & Message Filtering**: Enables selective message pruning (`create_msg_delete`) after each analyst node. Raw tool calls (e.g. huge price data tables) are filtered out, leaving only clean structured markdown reports (`market_report`, `sentiment_report`, etc.) in state.
4. **Checkpoint Resume**: Supports persistent checkpointers (e.g. SQLite / Memory) so long multi-agent runs can be saved and resumed mid-graph without losing state or re-executing API calls.

---

## 3. Team Breakdown & Information Flow

### Stage 1: Data Gathering (Analyst Team)
- **Market / Technical Analyst**: Uses technical indicators (RSI, MACD, Moving Averages, Bollinger Bands) to evaluate price trends and momentum.
- **Sentiment Analyst**: Scrapes short-term market mood from StockTwits, Reddit, and social news sources.
- **News Analyst**: Analyzes recent company-specific news and macro economic events (e.g. FRED interest rate data).
- **Fundamentals Analyst**: Evaluates balance sheets, income statements, cash flows, and valuation metrics (P/E, EV/EBITDA).

**Data Filtering Mechanism**: Each analyst calls market tools, processes the raw tool output into a concise report, updates their respective report field (`market_report`, `sentiment_report`, etc.) in `AgentState`, and runs a clear-messages node (`create_msg_delete`) to prevent prompt context explosion.

### Stage 2: Synthesis & Debate (Researcher Team)
- **Bull Researcher**: Formulates a positive investment thesis using facts from the analyst reports.
- **Bear Researcher**: Formulates a cautious or short thesis highlighting risks, red flags, and overvaluations.
- **Research Manager**: Acts as judge/moderator. Reviews the Bull and Bear debate history (`InvestDebateState`), evaluates which side presented stronger empirical evidence, and synthesizes a structured `investment_plan`.

### Stage 3: Trade Order Construction (Trader Agent)
- The **Trader Agent** ingests the `investment_plan` alongside all analyst reports. It specifies precise trade parameters: ticker, direction (BUY/SELL/HOLD), quantity/weight, target price, stop-loss level, and time horizon.

### Stage 4: Risk Evaluation & Execution (Risk Management Team)
- **Aggressive, Neutral, and Conservative Analysts**: Evaluate the trader's proposal under 3 risk tolerances:
  - *Aggressive*: Focuses on upside potential and growth opportunity.
  - *Neutral*: Focuses on risk-adjusted returns and Sharpe ratio optimization.
  - *Conservative*: Focuses on capital preservation, drawdowns, and downside tail risk.
- **Portfolio Manager**: Serves as the ultimate decision-maker. Reviews the risk debate history (`RiskDebateState`), approves or rejects the order, and outputs `final_trade_decision`.

---

## 4. State Management & Shared Memory (`AgentState`)

The entire lifecycle is governed by `AgentState` (defined in `tradingagents/agents/utils/agent_states.py`), which inherits from LangGraph's `MessagesState`.

Key state attributes include:
```python
class AgentState(MessagesState):
    company_of_interest: str          # Target ticker (e.g. AAPL, RELIANCE.NS)
    asset_type: str                   # Asset class (stock, crypto)
    trade_date: str                   # Analysis date
    
    # Persistent Reports (Passed between teams)
    market_report: str
    sentiment_report: str
    news_report: str
    fundamentals_report: str
    
    # Sub-states for iterative debate
    investment_debate_state: InvestDebateState   # Stores Bull/Bear turn history & count
    investment_plan: str                         # Research Manager output
    trader_investment_plan: str                  # Trader proposal
    
    risk_debate_state: RiskDebateState           # Stores 3-tier risk discussion history
    final_trade_decision: str                    # Portfolio Manager final decision
    past_context: str                            # Long-term memory log
```

---

## 5. Multi-Provider LLM Client Architecture & API Configuration

TradingAgents provides a unified LLM layer supporting a wide range of providers:
- **Cloud Providers**: OpenAI (GPT-5/4), Google (Gemini 3/2), Anthropic (Claude), xAI (Grok), DeepSeek, Qwen (DashScope), GLM (Zhipu), MiniMax, OpenRouter, AWS Bedrock, Azure OpenAI.
- **Local & Custom Endpoints**: Ollama, OpenAI-compatible servers (vLLM, LM Studio, llama.cpp).

### Hybrid Model Strategy: Quick-Think vs. Deep-Think
To balance speed, cost, and reasoning power, TradingAgents supports dual-tier LLM configuration:
- **`quick_think_llm`** (e.g. `gpt-5.4-mini`, `gemini-2.5-flash`, `claude-3-5-haiku`): Used for repetitive tasks, single-analyst reports, and initial debates.
- **`deep_think_llm`** (e.g. `gpt-5.5`, `gemini-3.1-pro`, `claude-3-7-sonnet`): Used for complex reasoning nodes like **Research Manager** synthesis and **Portfolio Manager** final trade approval.

### Flexible API Key Fallback
If you do not have API keys for every provider, you can configure a single provider key (e.g., `OPENAI_API_KEY` or `GOOGLE_API_KEY`) and set `llm_provider` in your environment or configuration. All agents will automatically adapt and route through your chosen provider.

---

## 6. Learning & Exploration Roadmap

To master and customize TradingAgents, we follow a 5-Stage Learning Roadmap:

- [x] **Stage 1: High-Level Overview & Conceptual Understanding** (Documented in `01_project_overview.md`).
- [ ] **Stage 2: LangGraph State & Execution Flow Deep Dive** (`02_langgraph_execution_flow.md`) – Detailed look at `setup.py`, conditional routing, message pruning, and memory checkpointers.
- [ ] **Stage 3: Dataflows, Market Tools & Indicator Pipeline** (`03_dataflows_and_tools.md`) – How data is fetched from Yahoo Finance, Alpha Vantage, FRED, and Polymarket.
- [ ] **Stage 4: Setup, Configuration & Running locally** (`04_setup_and_execution.md`) – Environment variables (`.env`), API key configuration, CLI usage, and local LLM execution.
- [ ] **Stage 5: Customization & Extension** (`05_customization_and_experiments.md`) – Adding custom agents, prompt tuning, strategy backtesting, and performance benchmarking.
