# 0G Builder Grants

**Free AI compute for Web3/AI protocol builders. Build your single-employee company with AI.**

Powered by [0G Network](https://0g.ai) iAI credits. Administered by [MAD Bounty](https://madbounty.org).

---

## What You Get

Access to 100+ AI models (Claude, GPT, Gemini, DeepSeek, GLM, and more) via a single OpenAI-compatible API key on the 0G router. No credit card. No signup. Just build.

**Probe Grant** — $10 flat / 24 hours → apply online, reviewed within 48h
**Full Grant** — $10/day / 10 days → issued after Probe demonstrates real progress
**Extended Grant** — custom amount / custom duration → for builders showing strong traction

In exchange: **5% of your protocol's fees** go to the MAD Bounty treasury for the first 90 days after launch. Good-faith commitment, recorded in your GitHub repo.

---

## Who This Is For

Individuals who want to experiment with a **single-employee company powered by AI**. No team needed, no funding needed — just an idea and the will to ship.

We fund builders working on:
- AI agent infrastructure (coordination, memory, payments, verification)
- Web3 protocols with AI as a core component
- Tools built on [MAD Bounty](https://madbounty.org) or 0G Network
- Anything where AI is your coworker, not just a feature

---

## How to Apply

**1. Create your own grant repo**

Make a public GitHub repo for your project and add `APPLICATION.md` to the root. This is **your** repo — not ours. We read it to verify your application.

```markdown
# [Your Project Name] — Grant Application

## What I'm Building
2-4 sentences: what it does, who it's for, why it needs AI compute.

## Why 0G / MAD Bounty
How your project connects to AI agents, Web3, or the MAD Bounty ecosystem.

## Wallet Address
Your Base mainnet address for future fee commitments.

## 5% Fee Commitment
I commit to routing 5% of [Project Name]'s protocol fees to the MAD Bounty
treasury (0x0b7c13C7678DB27221299697b1b3102867006430) for the first 90 days
after mainnet launch.

## Contact
Email or Telegram handle.
```

**2. Submit the form at [madbounty.org/grants](https://madbounty.org/grants)**

We verify your `APPLICATION.md` exists in your repo root and review within 48 hours.

**3. Receive your API key by email**

Use it immediately with any OpenAI-compatible SDK:
```python
from openai import OpenAI
client = OpenAI(base_url="https://router-api.0g.ai/v1", api_key="YOUR_KEY")
```

---

## Keeping Your Grant Active

Add a `updates/` folder to your repo and commit weekly updates showing what you built. No commit in 7 days = warning. No commit in 10 days = key flagged for review.

Apply for a renewal or extension by updating your `APPLICATION.md` with what you shipped. Extended grants have no fixed ceiling — strong progress unlocks more compute.

---

## Full Guide

Read [GUIDE.md](./GUIDE.md) for:
- Complete API docs (Python, JS, curl, AI-agent-ready format)
- Model selection and cost guidance
- 0G router tips: reasoning models, streaming, caching, error codes
- How to structure your updates
- Fee commitment mechanics and MAD Bounty integration

---

## Active Grantees

See [`grants/`](./grants/) for the registry.

---

## Questions

Open an issue on this repo or reach out at [madbounty.org](https://madbounty.org).
