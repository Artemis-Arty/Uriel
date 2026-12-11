# Uriel 💨🔥

**"THE HEAVENS SHALL WITNESS YOUR JUDGMENT!"**

A Discord moderation + personality bot built around Uriel, the Demon-like Judge of Fire from *Omniscient Reader's Viewpoint*. Replies in character through an LLM, roasts unauthorized users, and "poofs" (deletes) messages on command.

## Features

- **💬 NLP chat** — `@Uriel` or DM him and he replies in character (Groq API), with your server's role hierarchy, booster/staff status, and user IDs fed to the model so he addresses people correctly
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
| `GROQ_API_KEY` | for NLP | Key from <https://console.groq.com/keys> — without it, mentions fall back to static roasts |
| `DATABASE_URL` | optional | Neon/Postgres connection string — without it, data lives in `uriel_data.json` |
| `GROQ_MODEL` | optional | Default `openai/gpt-oss-120b` |
| `GROK_COOLDOWN_MS` | optional | Per-user gap between model calls (default `5000`) |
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
| `uriel help` / `!help` | anyone | Help embed with your access level |
| `uriel ping` / `!ping` | anyone | Diagnostics (intents, counts) |
| `poofperm grant\|revoke\|list @user` | peak | Event winner tier |
| `poofperm staff grant\|revoke\|list @user` | peak | Staff rank-ladder tier |
| `poofleave setup` | owner / Co-Owner | Post the On Leave button |

Prefixes accepted: `uriel`, `poofie`, `p!`, `p.`, `!`, `.`, `?`, `$`, `;`

## Persona

Edit **`uriel_prompt.txt`** and restart to change Uriel's personality. A built-in copy in `index.js` is used if the file is missing.

## Storage

- **No `DATABASE_URL`** → `uriel_data.json` (debounced, atomic writes, auto-migrates legacy `poofie_data.json`)
- **`DATABASE_URL` set** → three Postgres tables (`event_winners`, `staff_poof`, `on_leave`), created automatically
- DB unreachable at boot or on write → clean fallback to JSON, never a dead bot

## Stack

[discord.js](https://discord.js.org) · [Groq](https://console.groq.com) · [Neon](https://neon.tech) (optional) · Node ≥ 18
