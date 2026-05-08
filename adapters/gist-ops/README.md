# gist-ops Adapter

Create, update, read, and list GitHub Gists from an AI agent.

---

## Setup

### 1. Create a PAT with `gist` scope

- Go to: `github.com/settings/tokens`
- Create a **Fine-grained token** or **Classic token**
- Required scope: `gist` only
- Copy the token (you won’t see it again)

### 2. Add the repo secret

- Go to your repo: Settings → Secrets and variables → Actions → New repository secret
- **Name:** `GIST_TOKEN`
- **Value:** paste your token
- Save

### 3. Copy the workflow

Copy `workflow.yml` to `.github/workflows/gist-ops.yml` in your repo.

### 4. Create the queue and result files

Create these two files in your repo:
- `spaces/gist-ops/queue.json` — seed with a `list_gists` op
- `spaces/gist-ops/result.json` — placeholder `{}`

---

## Operations

### `create_gist`
Creates a new gist. Returns `gist_id`, `html_url`, `raw_url`, `all_files`.

### `update_gist`
Updates an existing gist by ID. Returns `gist_id`, `html_url`, `updated_at`.

### `get_gist`
Fetches a gist by ID. Returns metadata and `all_files` raw URLs.

### `list_gists`
Lists your 30 most recently updated gists.

See [`queue.example.json`](queue.example.json) for full request shapes and [`result.example.json`](result.example.json) for response shapes.

---

## Notes

- Secret gists (`"public": false`) are unlisted — accessible to anyone with the URL
- `raw_url` may change after edits — use `get_gist` to refresh URLs
- The workflow only triggers on pushes to `spaces/gist-ops/queue.json`
