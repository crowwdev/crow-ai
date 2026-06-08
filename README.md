<div align="center">

# 🐦‍⬛ Crow AI

<br>

**One API key. Every frontier model. Fair pricing.**

<sub>OpenAI-compatible · Community-first · Built in the open</sub>

<br>

[![Discord](https://img.shields.io/badge/Discord-discord.gg%2Fcrow-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/crow)
[![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](https://status.crowllm.com)
[![License](https://img.shields.io/badge/license-MIT-white?style=flat-square)](LICENSE)

<br>

**→ [discord.gg/crow](https://discord.gg/crow) ←**

<sub>Get your API key, ask questions, follow updates, and hang out with the community.</sub>

<br>

[Website](https://crowllm.com) · [Discord](https://discord.gg/crow) · [Docs](https://docs.crowllm.com) · [Status](https://status.crowllm.com)

</div>

---

> [!NOTE]
> **Currently available:** Chat completions with streaming. Image generation, audio, embeddings and other endpoints are coming — follow [Discord](https://discord.gg/crow) for updates.

---

## What is Crow AI?

Crow AI is an OpenAI-compatible API that routes your requests to frontier models — GPT-4o, Claude, Gemini, DeepSeek, and more — behind a single key.

No vendor lock-in. No per-seat pricing. No surprise bills. Just credits, fair rates, and one endpoint.

---

## Quick Start

```
Base URL    https://api.crowllm.com/v1
Auth        Bearer YOUR_API_KEY
```

<table>
<tr>
<td width="50%">

**1 — Join Discord**

Open [discord.gg/crow](https://discord.gg/crow) — the community lives here

</td>
<td width="50%">

**2 — Sign up**

Create your account at [crowllm.com](https://crowllm.com)

</td>
</tr>
<tr>
<td>

**3 — Get your key**

Dashboard → API Keys → New Key

</td>
<td>

**4 — Build**

Point any OpenAI SDK at the base URL and start calling models

</td>
</tr>
</table>

> New accounts get free starter credits. No credit card required to try.

---

## Code Examples

<details>
<summary><b>Chat — curl</b></summary>
<br>

```bash
curl https://api.crowllm.com/v1/chat/completions \
  -H "Authorization: Bearer $CROW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [
      { "role": "user", "content": "Write a Python hello world." }
    ],
    "stream": true
  }'
```

</details>

<details>
<summary><b>Chat — Python</b></summary>
<br>

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_CROW_API_KEY",
    base_url="https://api.crowllm.com/v1",
)

res = client.chat.completions.create(
    model="claude-sonnet-4-5",
    messages=[{"role": "user", "content": "Say hello."}],
)

print(res.choices[0].message.content)
```

</details>

<details>
<summary><b>Chat — JavaScript / TypeScript</b></summary>
<br>

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.CROW_API_KEY,
  baseURL: "https://api.crowllm.com/v1",
});

const res = await client.chat.completions.create({
  model: "gemini-2.5-pro",
  messages: [{ role: "user", content: "What day is it?" }],
});

console.log(res.choices[0].message.content);
```

</details>

<details>
<summary><b>Streaming — Python</b></summary>
<br>

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_CROW_API_KEY",
    base_url="https://api.crowllm.com/v1",
)

stream = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": "Count to 10 slowly."}],
    stream=True,
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

</details>

<details>
<summary><b>Tool calling — Python</b></summary>
<br>

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_CROW_API_KEY",
    base_url="https://api.crowllm.com/v1",
)

res = client.chat.completions.create(
    model="gpt-4o",
    tool_choice="required",
    messages=[{"role": "user", "content": "Get the weather for Istanbul."}],
    tools=[{
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the weather for a city.",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
                "additionalProperties": False,
            },
        },
    }],
)

print(res.choices[0].message.tool_calls)
```

</details>

---

## Supported Models

| Provider | Models |
| :--- | :--- |
| **OpenAI** | GPT-4o, GPT-4.1, o1, o3, o4-mini |
| **Anthropic** | claude-opus-4, claude-sonnet-4, claude-haiku-3.5 |
| **Google** | Gemini 2.5 Pro, Flash · Vertex AI |
| **DeepSeek** | deepseek-chat, deepseek-reasoner |
| **AWS Bedrock** | Claude, Llama, Titan via Bedrock |
| **xAI** | Grok-2, Grok-3 |
| **Mistral** | mistral-large, codestral |
| **Cohere** | command-r-plus |
| **+ more** | Qwen, ERNIE, GLM, SiliconFlow, Moonshot, Perplexity, Ollama, OpenRouter, and more |

Full model catalog: [crowllm.com/models](https://crowllm.com/models)

---

## Works With

Any tool that supports a custom OpenAI base URL works with Crow AI out of the box:

| Category | Tools |
| :--- | :--- |
| **Coding agents** | Cursor, Kilo Code, Cline, Roo Code, Continue.dev, Zed, Aider |
| **Chat clients** | LibreChat, Open WebUI, LobeChat, AnythingLLM, Cherry Studio, Chatbox |
| **SDKs** | openai-python, openai-node, LangChain, LlamaIndex, Vercel AI SDK |

---

## Self-Hosting

Crow AI is fully open source. Run your own instance:

```bash
git clone https://github.com/crowwdev/crow-ai.git
cd crow-ai
cp .env.example .env
# edit .env with your settings
docker compose up -d
```

Runs on port `3000`. SQLite by default, MySQL and PostgreSQL also supported.

Full guide: [docs.crowllm.com/self-hosting](https://docs.crowllm.com/self-hosting)

---

## Community

The best place to be is the Discord. It's where the community lives, keys are distributed, features get decided, and the team is reachable.

<div align="center">

**[→ Join at discord.gg/crow ←](https://discord.gg/crow)**

</div>

---

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

[crowllm.com](https://crowllm.com) · [discord.gg/crow](https://discord.gg/crow) · [docs.crowllm.com](https://docs.crowllm.com) · [status.crowllm.com](https://status.crowllm.com)

<sub>Built with the community, for the community.</sub>

</div>
