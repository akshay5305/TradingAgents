# Stage 2: LangGraph Execution Flow & State Mechanics Deep Dive

## 1. Introduction & Overview

In Stage 1, we established the high-level architecture of TradingAgents. In this Stage 2 document, we explore **how LangGraph physically executes the agent graph**, manages node transitions, prunes conversation memory to prevent token overflow, and controls cyclic debate rounds.

---

## 2. Graph Definition & Topology (`setup.py`)

The graph topology is assembled in `tradingagents/graph/setup.py` using `langgraph.graph.StateGraph(AgentState)`.

### Analyst Sub-Graph Structure
For each enabled analyst (Market, Sentiment, News, Fundamentals), LangGraph sets up a 3-node loop:
```
[ Analyst Node ] ── (tool call?) ──> [ Tool Node ] ──> [ Analyst Node ]
        │
 (report complete)
        ▼
[ Msg Clear Node ] ──> [ Next Analyst Node / Bull Researcher ]
```

1. **Analyst Node** (e.g. `Market Analyst`): Generates prompt, calls tools if data is required.
2. **Conditional Check** (`should_continue_market`):
   - If the last message contains `tool_calls`, route to `tools_market`.
   - If no tool calls remain, route to `Msg Clear Market`.
3. **Tool Node** (`tools_market`): Executes tool functions (e.g. fetching YFinance historical data, computing RSI/MACD), returns results as `ToolMessage`, and loops back to `Market Analyst`.
4. **Message Clear Node** (`create_msg_delete`): Wipes the raw tool call conversation history from `state["messages"]`, while preserving the analyst's final summary report in `state["market_report"]`.

---

## 3. Debate mechanics & Conditional Logic (`conditional_logic.py`)

TradingAgents uses two cyclic debate loops driven by `ConditionalLogic`:

### 1. Research Debate Loop (Bull vs. Bear)
- **Debaters**: `Bull Researcher` and `Bear Researcher`.
- **State**: Tracked in `state["investment_debate_state"]` (`InvestDebateState`).
- **Turn-taking Logic** (`should_continue_debate`):
  ```python
  def should_continue_debate(self, state: AgentState) -> str:
      # Max turn limit check: count >= 2 * max_debate_rounds
      if state["investment_debate_state"]["count"] >= 2 * self.max_debate_rounds:
          return "Research Manager"
      if state["investment_debate_state"]["current_response"].startswith("Bull"):
          return "Bear Researcher"
      return "Bull Researcher"
  ```
- **Exit Condition**: Once the maximum debate rounds (`max_debate_rounds`, default: 1 round = 2 turns) are completed, the graph transitions to the `Research Manager`, which reads the full `history` and outputs the unified `investment_plan`.

### 2. Risk Management Discussion Loop (Aggressive vs. Conservative vs. Neutral)
- **Debaters**: `Aggressive Analyst`, `Conservative Analyst`, `Neutral Analyst`.
- **State**: Tracked in `state["risk_debate_state"]` (`RiskDebateState`).
- **Turn-taking Logic** (`should_continue_risk_analysis`):
  ```python
  def should_continue_risk_analysis(self, state: AgentState) -> str:
      # Max turn limit check: count >= 3 * max_risk_discuss_rounds
      if state["risk_debate_state"]["count"] >= 3 * self.max_risk_discuss_rounds:
          return "Portfolio Manager"
      if state["risk_debate_state"]["latest_speaker"].startswith("Aggressive"):
          return "Conservative Analyst"
      if state["risk_debate_state"]["latest_speaker"].startswith("Conservative"):
          return "Neutral Analyst"
      return "Aggressive Analyst"
  ```
- **Exit Condition**: After 3 turns (one per analyst), the graph transitions to `Portfolio Manager` for final execution approval.

---

## 4. Message Pruning & Context Length Management

A major challenge in multi-agent financial LLM applications is **prompt bloat**. Fetching 100 historical prices or 20 news articles creates thousands of tokens of raw JSON/tables.

### How TradingAgents Solves Prompt Bloat
1. **Isolated Message Histories**: Raw tool output lives temporarily inside `state["messages"]`.
2. **Report Extraction**: When an analyst completes its thought, its final output is stored in dedicated string fields:
   - `state["market_report"]`
   - `state["sentiment_report"]`
   - `state["news_report"]`
   - `state["fundamentals_report"]`
3. **`RemoveMessage` Pruning (`create_msg_delete`)**:
   - The message clearer node emits `RemoveMessage` objects for all raw messages accumulated during that analyst's phase.
   - Subsequent agents (e.g. Researchers, Traders) only read the clean, structured report strings rather than thousands of raw tool output lines.

---

## 5. State Persistence & Checkpointing (`checkpointer.py`)

TradingAgents supports optional state checkpointing (`checkpoint_enabled = True`).

- **Mechanism**: Saves the state of `AgentState` after every node execution.
- **Benefits**:
  - **Fault Tolerance**: If an API call fails or times out mid-run, the process can resume from the last completed node without repeating previous LLM or tool calls.
  - **Auditability**: Complete step-by-step history of intermediate agent outputs can be inspected and logged.

---

## 6. Next Steps (Stage 3 & Beyond)

In **Stage 3** (`03_dataflows_and_tools.md`), we will inspect the data layer (`tradingagents/dataflows`), covering how market data, financial statements, news headlines, and social sentiment are fetched, validated, and converted into agent tools.
