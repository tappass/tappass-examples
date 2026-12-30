# Pipeline Configuration & Starter Templates

TapPass governs agents through curated **Templates** (multi-rule starter sets) and individual rules. The YAML files in this folder show illustrative `starter`, `standard`, and `regulated` governance profiles.

## Built-in Templates (recommended)

Browse TapPass's curated starter Templates and preview verdicts locally before enforcing them on live traffic:

```bash
# List built-in starter Templates (works offline)
tappass template list

# Inspect a Template's rules
tappass template get owasp-agentic-baseline

# Test a prompt or tool call offline against a Template
tappass try --local --template owasp-agentic-baseline "Verify refund for Jan Peeters, IBAN BE68 5390 0754 7034"
```

Once connected to a workspace (`tappass login`), apply a curated Template in Watching mode from the console (**Rules → Templates**) or CLI (`tappass rule blueprint apply`). See [Policies & Templates](https://docs.tappass.ai/policies/templates/) for the full catalog.

## Reference YAML profiles

- `starter.yaml` — Minimal governance profile for development
- `standard.yaml` — Production-ready governance profile
- `regulated.yaml` — Strict compliance profile (EU AI Act, GDPR, NIS2)
