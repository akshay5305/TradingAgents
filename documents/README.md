# TradingAgents Learning & Documentation Hub

Welcome to the **TradingAgents** documentation and learning center! This documentation hub breaks down the entire open-source framework into digestible, structured learning stages.

---

## 📚 Table of Contents & Learning Roadmap

| Stage | Document | Description |
| :--- | :--- | :--- |
| **Stage 1** | [01_project_overview.md](01_project_overview.md) | High-level framework overview, multi-agent hierarchy, LangGraph philosophy, and core objectives. |
| **Stage 2** | [02_langgraph_execution_flow.md](02_langgraph_execution_flow.md) | LangGraph graph topology, cyclic debate loops, context length message pruning, and state persistence. |
| **Stage 3** | [03_dataflows_and_tools.md](03_dataflows_and_tools.md) | Ingestion layer, market data vendors (YFinance, Alpha Vantage, FRED, Polymarket), indicators, and ticker handling. |
| **Stage 4** | [04_setup_and_execution.md](04_setup_and_execution.md) | Environment configuration (`.env`), API keys setup, Ollama local model running, interactive CLI, and Python SDK usage. |
| **Stage 5** | [05_customization_and_experiments.md](05_customization_and_experiments.md) | Adding custom agents, prompt tuning, debate round configuration, and backtesting experiments. |

---

## 💡 Key Architectural Takeaways

1. **Role-Based Specialization**: Separates market analysis, thesis research, trade construction, and risk management into distinct teams.
2. **LangGraph Powered**: Uses state graphs with cyclic debate nodes (`Bull vs. Bear`, `Aggressive vs. Conservative vs. Neutral`) and message pruning to optimize context window usage.
3. **Multi-Provider LLM & Local Model Support**: Seamlessly switches between OpenAI, Gemini, Claude, DeepSeek, Qwen, OpenRouter, and local models via Ollama.
4. **Data Vendor Flexibility**: Ingests market data with automatic look-ahead filtering and graceful fallback across vendors.
