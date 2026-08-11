# Stage 5: Customization, Prompt Engineering, & Experimentation

## 1. Customizing Agent Prompts & Roles

Agent system prompts are located under `tradingagents/agents/`:
- `analysts/`: System prompts and schemas for Market, Sentiment, News, and Fundamentals Analysts.
- `researchers/`: Prompts for Bull Researcher, Bear Researcher, and Research Manager.
- `trader/`: Trader agent execution order prompt.
- `risk_mgmt/`: Aggressive, Conservative, Neutral debaters & Portfolio Manager.

### Adding a New Custom Agent Node
To add a new analyst (e.g. `Macro / ESG Analyst`):
1. **Define Node & Prompt**: Create factory function in `tradingagents/agents/analysts/esg_analyst.py`.
2. **Add State Field**: Add `esg_report: str` to `AgentState` in `agent_states.py`.
3. **Register Spec**: Add `"esg"` to `ANALYST_NODE_SPECS` in `tradingagents/graph/analyst_execution.py`.
4. **Update Graph Setup**: Add node to `setup.py`.

---

## 2. Fine-Tuning Debate Parameters & Reasoning Effort

You can adjust debate intensity and LLM reasoning depth via environment variables or `default_config.py`:

```env
# Increase debate rounds for deeper debate
TRADINGAGENTS_MAX_DEBATE_ROUNDS=2
TRADINGAGENTS_MAX_RISK_ROUNDS=2

# Adjust provider-specific reasoning budget
TRADINGAGENTS_OPENAI_REASONING_EFFORT="high"
TRADINGAGENTS_GOOGLE_THINKING_LEVEL="high"
TRADINGAGENTS_ANTHROPIC_EFFORT="high"
```

---

## 3. Experimentation & Evaluation

- **Backtesting Date Fidelity**: Test how the agents perform on historical dates (e.g. pre-earnings announcements) by changing `trade_date`.
- **Cross-Model Comparisons**: Run identical dates and tickers across different backbone LLMs (e.g. GPT vs Gemini vs Claude vs Qwen vs Ollama local model) to observe strategy differences and risk sensitivity.
- **Decision Logs & Reflection**: Output decisions are logged to `~/.tradingagents/logs/` and `~/.tradingagents/memory/trading_memory.md` for historical reflection.
