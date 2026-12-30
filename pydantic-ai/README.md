# Pydantic AI: Type-Safe Agent with Governance

Type-safe structured output agent with TapPass governance on every LLM call.

## Setup

```bash
pip install "tappass>=0.12.0,<0.13" pydantic-ai
tappass login && tappass agent create my-agent  # or `tappass up` for self-hosted
```

## Run

```bash
export TAPPASS_API_KEY=tp_...
python main.py
```
