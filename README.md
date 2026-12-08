# 0G Builder Grants

**Free AI compute for Web3/AI protocol builders.**

Powered by [0G Network](https://0g.ai) iAI credits. Administered by [MAD Bounty](https://madbounty.org).

---

## What You Get

| Grant Type | Credits | Duration | How to Get |
|------------|---------|----------|------------|
| **Probe Grant** | $10 flat | 24 hours | Apply online → auto-reviewed |
| **Full Grant** | $10/day | 10 days | Operator-issued after Probe ships something |

Credits give you access to 100+ models on the 0G router (Claude, GPT, Gemini, GLM, DeepSeek, and more) via OpenAI-compatible API.

---

## The Deal

In exchange for credits, you commit **5% of your protocol's fees** to the [MAD Bounty treasury](https://madbounty.org) for the first 90 days after your protocol goes live.

This isn't enforced by a contract today — it's a public commitment recorded in this repo. We're building toward on-chain covenant tooling. For now, your word and your GitHub history are the record.

---

## How to Apply

### 1. Create your grant repo

Create a **public** GitHub repo for your project and add an `APPLICATION.md` file to the root. Use this template:

```
# [Project Name] — Grant Application

## What I'm Building
<!-- 2–4 sentences. What is it, who is it for, why does it need AI compute. -->

## Why 0G / MAD Bounty
<!-- How does your project connect to AI agents, Web3 protocols, or the MAD Bounty ecosystem. -->

## Wallet Address
<!-- Base mainnet address for future fee commitments -->

## 5% Fee Commitment
I commit to routing 5% of [Project Name]'s protocol fees to the MAD Bounty treasury
(0x0b7c13C7678DB27221299697b1b3102867006430) for the first 90 days after mainnet launch.

## Contact
<!-- Email or Telegram handle -->
```

### 2. Submit online

Go to **[madbounty.org/grants](https://madbounty.org/grants)** and fill in the form with your GitHub handle, repo URL, and email.

Your application is reviewed within 48 hours. If approved, you receive your API key by email.

---

## Using Your Key

```bash
curl https://router-api.0g.ai/v1/chat/completions \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

Base URL: `https://router-api.0g.ai/v1`  
Compatible with any OpenAI SDK — just set `base_url` and `api_key`.

---

## Renewal (Full Grant → Extension)

After your Probe Grant, if you've shipped something, create a folder in this repo under `updates/` via PR:

```
updates/
  your-github-handle/
    week-01.md   ← what you built, links to commits or deployed contracts
```

No update in 7 days = warning. No update in 10 days = key flagged for review.

A renewal application is a PR that updates your `APPLICATION.md` with what you shipped. The operator reviews and issues a new tranche.

---

## Active Grantees

See [`grants/`](./grants/) for the current registry.

---

## Questions

Open an issue on this repo or reach out via [MAD Bounty Discord](https://discord.gg/madbounty).
