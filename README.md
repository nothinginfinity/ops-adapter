# ops-adapter

> **GitHub Actions as MCP** — extend any AI agent with any REST API from a mobile device. No local runtime required.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## What Is This?

`ops-adapter` is a pattern that turns GitHub Actions into an MCP-equivalent tool layer for AI agents. Instead of running a local MCP server, agents write a command to a `queue.json` file, GitHub Actions executes the API call, and the result is written back to `result.json`.

The agent only needs two capabilities it already has:
- **Write a file** → `create_or_update_file` (sends the command)
- **Read a file** → `get_file_contents` (reads the response)

This means **any REST API in the world** can become an agent tool with:
- One GitHub Actions workflow file
- One repository secret (the API token)
- No local server, no npm install, no terminal

---

## Why This Matters

Most MCP servers require a running process on a local machine. That excludes:
- Mobile-only developers (iPhone, iPad)
- Cloud-native agent workflows with no persistent compute
- Multi-agent systems where agents live in different environments

`ops-adapter` eliminates that requirement entirely. It is the foundation of **M-MCP (Mobile Model Context Protocol)** — agent tool extension from any device, anywhere.

---

## How It Works

```
Agent
  │
  │  write queue.json
  ▼
spaces/{adapter}/queue.json     ← command input
  │
  │  GitHub Actions triggers on push
  ▼
.github/workflows/{adapter}.yml ← calls external API with secret token
  │
  │  writes result back to repo [skip ci]
  ▼
spaces/{adapter}/result.json    ← response output
  │
  │  read result.json
  ▼
Agent
```

**Total agent tool calls: 2.** Wait time: ~30–60 seconds.

---

## Quick Start

### 1. Fork or use as template

Click **"Use this template"** on GitHub to create your own copy.

### 2. Pick an adapter

See the [adapters/](adapters/) folder. Each adapter has its own README with setup instructions.

### 3. Add the secret

Each adapter needs one repository secret. From your repo:
> Settings → Secrets and variables → Actions → New repository secret

### 4. Copy the workflow

Copy the adapter’s `workflow.yml` into your repo at `.github/workflows/{adapter}.yml`.

### 5. Write a command

Write a `queue.json` to `spaces/{adapter}/queue.json`. The workflow fires automatically.

### 6. Read the result

After ~30–60 seconds, read `spaces/{adapter}/result.json` for the API response.

---

## Available Adapters

| Adapter | Service | Secret | Ops |
|---------|---------|--------|-----|
| [`gist-ops`](adapters/gist-ops/) | GitHub Gists | `GIST_TOKEN` | create, update, get, list |

---

## Candidate Adapters

Want to contribute? These are ready to be built — each needs one YAML file and one secret.

| Service | What it unlocks | Token type |
|---------|----------------|------------|
| **Slack** | Send messages, read channels | Bot token (`xoxb-`) |
| **Notion** | Create/update pages and databases | Integration token |
| **Linear** | Create issues, update project state | API key |
| **OpenAI** | Completions, embeddings, file uploads | API key (`sk-`) |
| **Stripe** | Payment links, balance, customers | Secret key (`sk_`) |
| **Twilio** | Send SMS, read message logs | Account SID + Auth token |
| **Cloudflare** | Purge cache, deploy Workers | API token |
| **Vercel** | Trigger deployments, read logs | Access token |
| **Airtable** | Read/write records and tables | Personal access token |
| **Cal.com** | Create bookings, read availability | API key |

---

## Building a New Adapter

See [`template/`](template/) for a blank adapter template and [`specs/ops-adapter-spec.md`](specs/ops-adapter-spec.md) for the full specification.

The steps are always the same:
1. Add a secret to the repo (`{SERVICE}_TOKEN`)
2. Copy `template/workflow.template.yml` → `.github/workflows/{adapter}.yml`
3. Fill in the API logic (the `script:` block)
4. Create `spaces/{adapter}/queue.json` and `result.json`
5. Add a row to the adapter table above

---

## Relationship to QA.Stone

Ops adapters are `SKILL` type QA.Stones with `glow_channel: skill.ops`. See the [QA.Stone spec](https://github.com/nothinginfinity/repo-copilot/blob/main/specs/qa-stone-spec-v0.1.md) for the full architecture.

---

## Security

- Each secret is scoped to one service — a compromised adapter can’t affect others
- Secrets are write-only — no workflow log or agent can read them back
- Use fine-grained PATs with minimum required scopes
- `[skip ci]` on result commits prevents infinite workflow loops
- Never write token values into queue files

---

## License

MIT — use freely, fork freely, build freely.
