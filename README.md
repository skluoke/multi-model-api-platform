# Multi-Model API Platform

One API key to access leading LLMs — OpenAI, Claude, Gemini, Grok, Kimi, DeepSeek and open models — with unified billing, rate limiting, fallback routing and observability.

## Features
- Multi-provider routing with automatic fallback
- Per-key quotas, rate limiting and usage dashboards
- Cost-aware model selection across providers
- Tenant isolation and API key protection

## Example
```python
from openai import OpenAI

client = OpenAI(base_url="https://api.example.com/v1", api_key="YOUR_API_KEY")

response = client.chat.completions.create(
    model="grok-4",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

## Status
Actively developed and operated by our studio. Built with Python, Node.js, Linux and cloud infrastructure.
