# AI API Service — Uncensored Local LLM API

OpenAI-compatible API powered by local RTX 5090. No censorship, full privacy, cheaper than OpenAI.

![API](https://img.shields.io/badge/API-OpenAI_Compatible-green)
![GPU](https://img.shields.io/badge/GPU-RTX_5090-blue)
![Models](https://img.shields.io/badge/Models-5+-orange)

## Why Use This?

| Feature | OpenAI | Us |
|---------|--------|-----|
| Price | $20/mo | **$10-40/mo** |
| Censorship | Heavy | **None** |
| Privacy | Data shared | **Your data stays private** |
| Models | GPT-4o only | **5+ open models** |
| Speed | Variable | **143 tok/s guaranteed** |

## Available Models

| Model | Size | Speed | Plans |
|-------|------|-------|-------|
| llama3.2:3b | 3B | 500+ tok/s | All |
| llama3 | 8B | 300+ tok/s | All |
| qwen3:14b | 14B | 200+ tok/s | Pro+ |
| gemma4:26b | 26B | 143 tok/s | Pro+ |
| qwen3:32b | 32B | 80 tok/s | Ultra |

## Pricing

| Plan | Price | RPM | Monthly Tokens | Models |
|------|-------|-----|----------------|--------|
| Basic | $10/mo | 20 | 500K | 3B, 8B |
| Pro | $25/mo | 60 | 2M | + 14B, 26B |
| Ultra | $40/mo | 120 | 5M | + 32B |

## Quick Start

```python
import openai

client = openai.OpenAI(
    base_url="https://api.your-domain.com/v1",
    api_key="sk-your-api-key"
)

response = client.chat.completions.create(
    model="gemma4:26b",
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.choices[0].message.content)
```

## 100% OpenAI Compatible

Works with any OpenAI SDK — Python, Node.js, curl. Just change `base_url`.

```bash
curl https://api.your-domain.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-key" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemma4:26b", "messages": [{"role": "user", "content": "Hi"}]}'
```

## Payment

USDT (TRC-20) — instant activation after payment.

## Contact

DM for API key: @BunschaBY (Telegram)
GitHub: https://github.com/mjasuhaby
