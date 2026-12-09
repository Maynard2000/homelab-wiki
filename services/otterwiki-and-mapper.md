# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two complementary services power the homelab's knowledge and code-inspection layers: **OtterWiki** (the human-readable wiki at `http://wiki.home`) and **raphael-mapper** (a stateless AST/Web-Contract microservice on `orin-nano`). Both are deployed via Ansible from `~/homelab-iac` and serve distinct roles — OtterWiki is the documentation layer; raphael-mapper is the code-inspection engine powering Raphael's Scout & Surgeon editing pipeline.

---

## Node Inventory

| Host | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `orin-nano` (`192.168.1.116`) | raphael-mapper + LLM inference |

---

## OtterWiki (`http://wiki.home`)

### What It Is

OtterWiki is a Dockerized Markdown wiki serving as the homelab's living knowledge base. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

### How Raphael Writes to the Wiki

The `wiki_write` tool (`lab-runner/tools/wiki_write.py`) creates or updates Markdown pages by SSHing into the wiki host:

1. **Path sanitization** — `lint_wiki_path()` validates the slug (no spaces; alphanumeric, hyphens, underscores, dots).
2. **Markdown linting** — `lint_markdown()` enforces a minimum of 10 characters and checks structural validity.
3. **Base64 transport** — Content is base64-encoded and piped over SSH via `run_wiki_ssh()` (15-second timeout).
4. **Remote commit** — On the host, the file is written into `/opt/otterwiki/app-data/repository`, staged with `git add`, and committed as `Raphael <raphael@homelab.local>`.
5. **Result** — Returns the published URL: `http://wiki.home/<page-path>`.

### Automated Curation (`curate_wiki`)

The `curate_wiki` tool runs a background daemon that:

- **Tracks Git changes** in both `~/homelab-iac` and `~/lab-runner` by comparing HEAD SHAs against stored state in `~/.cache/raphael_wiki_state.json`.
- **Queries RAG** (`RAG_URL/search`) for context on changed files.
- **Plans subjects** via `_wiki_planner.py`, which scans Ansible playbooks, tool files, and config to identify wiki-worthy topics.
- **Respects user activity** — pauses curation when the user is actively interacting (checks `web.TASKS` and a 20-second idle window).
- **Updates the home page** with a timestamped index of curated subjects organized by tracks.

---

## raphael-mapper (`orin-nano`)

### What It Is

A stateless FastAPI microservice that parses source repositories on the fly into an **Abstract Syntax Tree (AST)**, **Web Contract Map**, and **Config Key Map**. It enables Raphael's Scout & Surgeon pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Target host** | `orin-nano` (`192.168.1.116`) |
| **Port** | `8003` |
| **Install directory** | `/opt/raphael-mapper` (isolated Python venv) |
| **System user** | `raphael` (unprivileged, `nologin`) |
| **Systemd unit** | `raphael-mapper.service` |
| **Ansible playbook** | `~/homelab-iac/deploy_mapper.yml` |

### Supported Parsers

- **Python** (`parsers/py_parser.py` via stdlib `ast`) — extracts function/class signatures, imports, and call graphs.
- **Web Contract checks** — maps API endpoints, request/response shapes, and route definitions.
- **Config Key Map** — extracts configuration keys and their usage across files.

---

## How They Wire Together

```
┌─────────────────┐         SSH (base64)          ┌──────────────────────┐
│   lab-runner    │ ─────────────────────────────▶│  OtterWiki (wiki.home)│
│  (wiki_write,   │                               │  /opt/otterwiki/      │
│  curate_wiki)   │                               │  app-data/repository  │
└────────┬────────┘                               └──────────────────────┘
         │
         │ HTTP POST /search (RAG)
         ▼
┌─────────────────┐       HTTP :8003              ┌──────────────────────┐
│  _wiki_planner  │ ────────────────────────────▶ │  raphael-mapper      │
│  (LLM planning) │                               │  orin-nano           │
│                 │       HTTP /v1 (LLM)          │  192.168.1.116       │
│                 │ ────────────────────────────▶ │  llama-server        │
└─────────────────┘                               └──────────────────────┘
```

**Data flows:**

- **`_wiki_planner.py`** picks an available LLM backend by health-checking `ORIN_LLM_URL` (`agx-orin`) then `Z170N_LLM_URL` (`z170n`), falling back to `agx-orin`.
- **RAG queries** hit `RAG_URL/search` with a JSON payload `{"query": "...", "top_k": 5}` to retrieve relevant context for wiki curation.
- **raphael-mapper** on port `8003` is called during code-editing sessions to produce compact AST summaries — not directly involved in wiki writes, but its output informs the content Raphael generates.
- **Git state tracking** — `_wiki_planner.py` runs `git log --name-only` on both `IAC_DIR` and `RUNNER_DIR` to detect changed files, then synthesizes wiki subjects from those changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:55 PM EST.*
