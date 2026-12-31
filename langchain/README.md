# LangChain: ReAct Agent with Governance

TapPass governs both the LLM calls and tool executions in a LangChain agent.

## Setup

```bash
pip install "tappass>=0.12.0,<0.13" langchain langchain-openai
tappass login && tappass agent create my-agent  # or `tappass up` for self-hosted
```

## Run

```bash
export TAPPASS_URL=http://localhost:9620
export TAPPASS_API_KEY=tp_...
python agent.py
```
