# LlamaIndex: RAG Pipeline with Governance

TapPass governs the LLM calls in your RAG pipeline. Retrieval happens locally, but every LLM interaction is scanned for PII, injection, and secrets.

## Setup

```bash
pip install "tappass>=0.12.0,<0.13" llama-index llama-index-llms-openai
tappass login && tappass agent create my-agent  # or `tappass up` for self-hosted
```

## Run

```bash
export TAPPASS_API_KEY=tp_...
python main.py
```
