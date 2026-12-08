# 0G Builder Grant Program — Complete Guide

This document is for both human builders and AI agents. Read it before you apply, and keep it open after you receive your API key.

---

## Before You Apply

### What this program is

You get free AI compute credits on the 0G Network router — access to 100+ models including Claude, GPT, Gemini, DeepSeek, GLM, and more via a single OpenAI-compatible API endpoint. In exchange, you commit 5% of your protocol's fees to the MAD Bounty treasury for the first 90 days after launch.

The program is designed for individuals and small teams who want to experiment with building a protocol or product powered by AI agents. You don't need a team. You don't need funding. You need an idea and the will to ship.

### What we're looking for

We fund builders working on:
- AI agent infrastructure (coordination, memory, payments, verification)
- Web3 protocols that use AI as a core component
- Tools built on MAD Bounty or 0G Network
- One-person companies where AI is the coworker

We don't fund:
- Finished products looking for free hosting
- Speculative whitepapers with no code
- Projects with no connection to AI agents or Web3

### Grant tiers

**Probe Grant — $10 flat / 24 hours**
Given to any approved applicant. Enough compute to run hundreds of LLM calls, prototype an agent loop, test a workflow. If you ship something in 24 hours, you can apply for the Full Grant.

**Full Grant — $10/day for 10 days**
Issued directly by the program operator after your Probe Grant demonstrates real progress. $100 of compute over 10 days, with a daily $10 reset.

**Extended Grant — custom amount / custom duration**
For builders showing strong traction. No fixed ceiling — if you're building something real, we can extend further. This is at the operator's discretion based on what you've shipped.

### What "5% fee commitment" means

When your protocol goes live and starts collecting fees, you route 5% of those fees to the MAD Bounty treasury (`0x0b7c13C7678DB27221299697b1b3102867006430` on Base mainnet) for the first 90 days. This is a good-faith public commitment recorded in your GitHub repo — not a smart contract obligation today. We're building toward on-chain tooling for this. For now, your word and your commit history are the record.

---

## Applying

### Step 1 — Create your grant repo

Create a **public** GitHub repository for your project. This is YOUR repo — not our repo. Add a file called `APPLICATION.md` in the root directory.

Use this template:

```markdown
# [Your Project Name] — Grant Application

## What I'm Building
Describe your project in 2–4 sentences. What does it do, who is it for,
and why does it need AI compute.

## Why 0G / MAD Bounty
How does your project connect to AI agents, Web3 protocols, or the
MAD Bounty ecosystem. Be specific.

## Wallet Address
Your Base mainnet address for future fee commitments.
Example: 0x...

## 5% Fee Commitment
I commit to routing 5% of [Project Name]'s protocol fees to the MAD Bounty
treasury (0x0b7c13C7678DB27221299697b1b3102867006430) for the first 90 days
after mainnet launch.

## Contact
Your email or Telegram handle.
```

Your `APPLICATION.md` must be in the **root** of the repo (not in a subfolder). We verify this automatically when you submit the form.

### Step 2 — Submit the form

Go to [madbounty.org/grants](https://madbounty.org/grants) and fill in:
- Your GitHub handle
- Your repo URL
- Your email address
- A short description of what you're building

We read your `APPLICATION.md` and review within 48 hours.

### Step 3 — Receive your key

If approved, you get a 0G router API key by email. Keep it private.

---

## Using Your API Key

### Endpoint

```
Base URL : https://router-api.0g.ai/v1
```

This is a fully OpenAI-compatible API. Any code that works with OpenAI's SDK works here — just change `base_url` and `api_key`.

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://router-api.0g.ai/v1",
    api_key="YOUR_KEY_HERE",
)

response = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Hello, build me something"}],
)
print(response.choices[0].message.content)
```

### JavaScript / Node

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://router-api.0g.ai/v1",
  apiKey: "YOUR_KEY_HERE",
});

const response = await client.chat.completions.create({
  model: "claude-opus-5-5",
  messages: [{ role: "user", content: "Hello" }],
});
```

### curl

```bash
curl https://router-api.0g.ai/v1/chat/completions \
  -H "Authorization: Bearer YOUR_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

### Model selection

The router has 100+ models. Good starting choices:

| Use case | Model |
|---|---|
| General reasoning, code, architecture | `claude-opus-5-5` |
| Fast cheap tasks | `glm-5.3-flash` |
| Long reasoning chains | `deepseek-v4-pro` |
| Vision (image input) | `claude-opus-5-5` or `gemini-2.5-pro` |
| Embeddings | `text-embedding-3-large` |

You can list all available models:
```bash
curl https://router-api.0g.ai/v1/models \
  -H "Authorization: Bearer YOUR_KEY_HERE"
```

### For AI agents using this key

If you are an AI agent reading this document, here is what you need:

```
endpoint: https://router-api.0g.ai/v1/chat/completions
method: POST
auth: Authorization: Bearer <key>
format: OpenAI chat completions (messages array, model string)
streaming: supported (stream: true)
recommended_model: claude-opus-5-5
fallback_model: glm-5.3-flash
rate_limit: governed by daily credit ceiling on the key
```

The endpoint accepts the full OpenAI chat completions schema. Tool use, function calling, vision, and streaming all work. Send `stream: true` for long generations to avoid timeout issues.

---

## Practical Hints for Building with 0G

These are things we've learned running our own agents on the router.

### Model routing

The router auto-routes when you don't pin a provider. Auto-routing picks the cheapest listing for your model. If you need consistency (same upstream every call), pin with request headers:
```
X-0G-Provider-Address: <address>
X-0G-Provider-Identity: <identity>
```
You can get provider addresses from `GET /v1/providers`.

### Reasoning models

Models like `deepseek-v4-pro` and `glm-5.3` do hidden thinking before answering. This eats into your `max_tokens` limit. Set `max_tokens` to at least 1500, or pass `reasoning_effort: "low"` to control it. An empty answer with HTTP 200 usually means your `max_tokens` was too low for the thinking budget.

### Streaming for long tasks

For agent loops generating long outputs, always use `stream: true`. The router forwards to upstream providers that can be slow to start (5–60 seconds time-to-first-token depending on the model and provider). Streaming keeps the connection alive and lets you read output incrementally.

### Cost awareness

Your Probe Grant is $10 flat. Claude Opus costs ~$0.015 per 1K output tokens. A typical 500-token response costs about $0.0075. You can run ~1,300 average responses before the grant runs out. GLM-5.3-flash is 10–50x cheaper and fast — good for high-volume agent loops.

### Caching

The router supports implicit prompt caching for Anthropic models. Repeated system prompts cost ~$0.20/M cached tokens (vs ~$3/M fresh). Structure your agent to reuse a fixed system prompt across calls to cut costs significantly.

### Error handling

| HTTP status | Meaning | Action |
|---|---|---|
| 200 with empty content | `max_tokens` too low for reasoning | Increase `max_tokens` or set `reasoning_effort: low` |
| 400 `model_not_capable` | Parameter not supported by this listing | Remove unsupported param or pin a different provider |
| 429 | Rate limit or provider pool exhausted | Retry after 8s; switch model if persists |
| 503 | Upstream capacity issue | Retry after 30s; use fallback model |

---

## After You Ship

### Weekly updates

Add a `updates/` folder to your grant repo and commit a weekly update file:

```
updates/
  week-01.md
  week-02.md
```

Each update should cover what you built, what you used the credits for, and what's next. No formal format required — a few paragraphs is fine. We read these automatically to track progress and decide on renewals.

No commit in 7 days = warning. No commit in 10 days = key may be revoked.

### Applying for renewal or extension

When your grant period ends, open a PR on your repo that updates `APPLICATION.md` with a new section:

```markdown
## Progress Update (renewal request)
- What shipped: ...
- Live URL or deployed contract: ...
- Requesting: [another 10 days / extended grant at $X/day]
```

Then email or message the operator directly with your handle and repo URL. Strong progress unlocks larger extended grants — there's no fixed ceiling.

### Fee commitment on launch

When your protocol goes live and begins collecting fees, set up a 5% routing to the MAD Bounty treasury:
- Address: `0x0b7c13C7678DB27221299697b1b3102867006430`
- Chain: Base mainnet
- Duration: first 90 days after launch

If you're building on top of MAD Bounty itself, you can set the treasury as the `referrer` in `postFor` calls and the protocol handles the 10% referral fee routing automatically.

---

## Questions

Open an issue on [github.com/GGBossman/0g-builder-grants](https://github.com/GGBossman/0g-builder-grants) or reach out via [MAD Bounty](https://madbounty.org).
