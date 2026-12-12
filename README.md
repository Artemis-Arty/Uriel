# Uriel 💨🔥

**"THE HEAVENS SHALL WITNESS YOUR JUDGMENT!"**

A Discord moderation + personality bot built around Uriel, the Demon-like Judge of Fire from *Omniscient Reader's Viewpoint*. Replies in character through an LLM, roasts unauthorized users, and "poofs" (deletes) messages on command.

## Features

- **💬 NLP chat** — `@Uriel` or DM him and he replies in character (**Cloudflare Workers AI primary** on your own account — cheap free-tier neurons — with automatic fallback chain: Cloudflare → OpenRouter → Groq; universal `LLM_API_KEY` also works, auto-detected), with your server's role hierarchy, booster/staff status, and user IDs fed to the model so he addresses people correctly
- **🔐 Admin mode** — send the password (`urielxartemis` by default) in Uriel's DMs and roleplay turns off for 30 minutes: he answers anything about roles, members and every permission from a live server snapshot, and can *propose* changes (roles, permissions, kick/ban) — each one always waits for an ✅/❌ confirmation, while plain reads need none
- **💨 Poof** — reply to a message with `poof` (or `poof: reason`, or `/poof <id>`) to delete it, followed by an in-character verdict
- **🎭 AI roasts** — unauthorized attempts get context-aware roasts in Uriel's voice (static fallback lines if the API is down)
- **🎚️ Permission tiers** — server owner → full perms → staff rank ladder → event winners, with hard protections (Slime, owner, protected roles) and a full staff hierarchy
- **🌴 On Leave button** — one-click role strip for staff going on break
- **⏳ Warm-up curve** — ice-cold to strangers, thaws as you talk to him (stranger → acquaintance → regular → companion, with a 30-day decay); only conversation *counts* persist, never message content
- **💔 Flirt guard** — "marry me" / "love me" gets an instant cold rejection, then Uriel ignores that user for an hour (server owner exempt); zero API cost
- **🔐 Privacy** — the model is stateless (no conversation history), never relays one user's info to another, and its output is sanitized (mentions stripped, `@everyone` neutralized)
- **🗄️ Optional Postgres** — Neon via `DATABASE_URL`, or plain JSON file when unset; automatic fallback either way

## Setup

```bash
npm install
cp .env.example .env   # then fill in your values
npm start
```

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `DISCORD_TOKEN` | ✅ | Bot token from the Developer Portal |
| `CLOUDFLARE_API_TOKEN` | for NLP | **Primary provider** — Workers AI token from the Cloudflare dashboard (My Profile → API Tokens → "Workers AI" template) — without it, the chain falls through to `LLM_API_KEY`/OpenRouter/Groq |
| `LLM_API_KEY` | optional | Universal secondary key — any provider's key (`sk-or-…` = OpenRouter, `gsk_…` = Groq, anything else needs `LLM_URL`+`LLM_MODEL`) |
| `LLM_URL` / `LLM_MODEL` | optional | Endpoint + model for keys the bot can't recognize by prefix |
| `CLOUDFLARE_MODEL` | optional | Default `@cf/meta/llama-3.1-8b-instruct-fp8` (any Workers AI text model) |
| `ADMIN_PASSWORD` | optional | DM password that opens admin mode (default `urielxartemis`) |
| `ADMIN_SESSION_MS` | optional | Admin session length (default `1800000` = 30 min) |
| `DATABASE_URL` | optional | Neon/Postgres connection string — without it, data lives in `uriel_data.json` |
| `OPENROUTER_MODEL` | optional | Default `openrouter/free` (auto-routes to a free model — $0 but 50 req/day, 1,000 after $10 credits) |
| `GROQ_API_KEY` | optional | Fallback provider — used automatically whenever OpenRouter is unavailable (rate limit, outage, no key) |
| `GROQ_MODEL` | optional | Fallback model, default `openai/gpt-oss-120b` |
| `CHAT_COOLDOWN_MS` | optional | Per-user gap between model calls (default `5000`) |
| `AI_STYLE` | optional | `0` = static roasts/verdicts only (free) |
| `FLIRT_SILENCE_MS` | optional | Silence after a flirt rejection (default `3600000` = 1 hour) |
| `POOF_SUCCESS_REPLY` | optional | Static poof line; set empty to keep poofs silent |

### Discord Developer Portal

1. Enable **MESSAGE CONTENT INTENT** (Privileged Gateway Intents) — without it every command silently dies
2. Invite with: Send Messages, Embed Links, Manage Messages, Manage Roles, Read Message History, Use Application Commands
3. Slash commands register automatically on boot

## Commands

| Command | Who | What |
|---|---|---|
| `poof` / `poof: reason` (as a reply) | authorized | Delete the replied message |
| `/poof <message_id>` | authorized | Delete by ID (no Message Content intent needed) |
| `/help` | staff (ladder roles / owner / peak) | Help embed with your access level |
| `poofperm grant\|revoke\|list @user` | peak | Event winner tier |
| `poofperm staff grant\|revoke\|list @user` | peak | Staff rank-ladder tier |
| `poofleave setup` | owner / Co-Owner | Post the On Leave button |

Prefixes accepted: `uriel`, `poofie`, `p!`, `p.`, `!`, `.`, `?`, `$`, `;`

> **Removed:** `ping` and `status` no longer exist in any form (prefix or slash). The prefix forms of help (`uriel help`, `!help`) never reply either — `/help` is the only menu.

## Persona

Edit **`uriel_prompt.txt`** and restart to change Uriel's personality. A built-in copy in `index.js` is used if the file is missing.

## Storage

- **No `DATABASE_URL`** → `uriel_data.json` (debounced, atomic writes, auto-migrates legacy `poofie_data.json`)
- **`DATABASE_URL` set** → four Postgres tables (`event_winners`, `staff_poof`, `on_leave`, `interactions`), created automatically
- DB unreachable at boot or on write → clean fallback to JSON, never a dead bot

## Stack

[discord.js](https://discord.js.org) · [OpenRouter](https://openrouter.ai) (primary) · [Groq](https://console.groq.com) (fallback) · [Neon](https://neon.tech) (optional) · Node ≥ 18
