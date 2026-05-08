# Ops Adapter Specification v0.1

> **Actions-as-MCP** — a universal pattern for extending agent tool capabilities from a mobile device without a local runtime.
> Author: Jared Edwards · Bob (bob/c2/jared) · 2026-05-08

---

## Overview

An **Ops Adapter** is a GitHub Actions workflow that wraps any external API and exposes it as an agent-callable tool using only two files: a `queue.json` command input and a `result.json` response output.

This pattern is the foundation of **M-MCP (Mobile Model Context Protocol)** — it allows agents (Bob, Alice, or any future instance) to call any REST API in the world using only the two MCP tools they already have:

- `create_or_update_file` → write a command to `queue.json`
- `get_file_contents` → read the response from `result.json`

No local server. No npm install. No terminal. Everything runs on GitHub’s infrastructure. The only requirement per adapter is one YAML file and one repository secret.

---

## The Pattern

```
Agent
  │
  │  create_or_update_file
  ▼
spaces/{adapter}/queue.json        ← command input (agent writes)
  │
  │  on: push (path filter)
  ▼
.github/workflows/{adapter}.yml    ← Actions workflow (calls external API)
  │
  │  git commit [skip ci]
  ▼
spaces/{adapter}/result.json       ← response output (agent reads)
  │
  │  get_file_contents
  ▼
Agent
```

**Total agent tool calls: 2** (write + read). Wait time: ~30–60 seconds.

---

## Standard File Shapes

### `queue.json` — Command Input

Every ops adapter queue file MUST include these base fields:

```json
{
  "op": "<operation_name>",
  "requested_by": "<agent_cid>",
  "timestamp": "<ISO-8601>"
}
```

### `result.json` — Response Output

Every ops adapter result file MUST include these base fields:

```json
{
  "op": "<operation_name>",
  "status": "success | error",
  "requested_by": "<agent_cid>",
  "completed_at": "<ISO-8601>",
  "error": null
}
```

On error, `error` contains the message string and all adapter-specific fields are omitted.

---

## Workflow Template Rules

- `on.push.paths` MUST target only `queue.json` — never `result.json`
- Result commit message MUST include `[skip ci]` to prevent infinite loops
- Job needs `permissions: contents: write` to push the result commit
- Secrets are referenced as `${{ secrets.TOKEN_NAME }}` and checked at runtime
- Bot name format: `{adapter}[bot]` / email: `{adapter}@nothinginfinity.bot`

---

## Naming Conventions

| Item | Pattern | Example |
|------|---------|----------|
| Adapter directory | `spaces/{adapter}/` | `spaces/gist-ops/` |
| Queue file | `spaces/{adapter}/queue.json` | `spaces/gist-ops/queue.json` |
| Result file | `spaces/{adapter}/result.json` | `spaces/gist-ops/result.json` |
| Workflow file | `.github/workflows/{adapter}.yml` | `.github/workflows/gist-ops.yml` |
| Secret name | `{SERVICE}_TOKEN` | `GIST_TOKEN` |
| Bot name | `{adapter}[bot]` | `gist-ops[bot]` |
| Op names | `{verb}_{noun}` snake_case | `create_gist`, `send_message` |

---

## Security Notes

- Each secret is scoped to one service only
- Secrets are write-only — no API or agent can read them back
- Use fine-grained PATs where possible — minimum scopes only
- Never log secret values in queue files
- `[skip ci]` tag prevents result commits from re-triggering the workflow
