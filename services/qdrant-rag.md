# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG stack gives the LLM semantic memory over the homelab. It pairs a **Qdrant** vector database (Docker container) with a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories.

---

## What Is Installed & Configured

| Component | Host | Port |
|-----------|------|------|
| Qdrant Vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Raphael-RAG Sidecar | `agx-orin` (`192.168.1.128`) | `8002` |
| Sync Client (`sync_rag.py`) | ai-master | — |

**Storage paths on `agx-orin`:**

- `/opt/raphael-rag/qdrant_storage` — Qdrant persistent volume
- `/opt/raphael-rag/server.py` — FastAPI sidecar source
- `/opt/raphael-rag/cache` — FastEmbed model cache
- `/opt/raphael-rag/venv` — Python virtualenv

**Client-side cache on ai-master:**

- `~/.cache/raphael_rag_hashes.json` — SHA-256 hash map for incremental sync

> **Note:** The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`. `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). Legacy playbooks (`deploy_rag.yml`, `migrate-tier0-to-orin-nano.yml`) targeting `orin-nano` are superseded.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` for persistence across restarts.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` list + optional `reset` flag). Each document is embedded using the `BAAI/bge-small-en-v1.5` model via FastEmbed, then upserted into Qdrant as `PointStruct` objects with payload fields: `source`, `path`, `text`. Returns `{"ok": true, "upserted": <count>}`.
- **`POST /search`** — Accepts a `query` string and optional `limit`. The query is prefixed with `"query: "` for better embedding alignment, vectorized, then passed to `qdrant.query_points()` with `with_payload=True`. Returns ranked results with `score`, `source`, `path`, and `text`.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). FastEmbed model weights are cached at `/opt/raphael-rag/cache` to avoid re-downloading on restart.

### Sync Client (`sync_rag.py`)

A Python tool registered as `TOOL_NAME = "sync_rag"` in the Raphael tool registry. It:

1. Walks `~/homelab-iac` and `~/lab-runner` for files with extensions `.md`, `.yaml`, `.yml`, `.py`
2. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
3. Computes a SHA-256 digest (first 16 chars) of each file's text content
4. Compares against `~/.cache/raphael_rag_hashes.json` to identify changed files
5. POSTs changed docs in batches of 15 to `{RAG_URL}/index`
6. Updates the hash cache on success

A `reset=True` flag clears the collection before re-indexing (useful after large refactors).

---

## How It Is Deployed & Wired Together

### Deployment via Ansible (`deploy-orin-rag.yml`)

The playbook targets `hosts: agx-orin` with `become: true` and performs:

1. **Directory creation** — `/opt/raphael-rag`, `qdrant_storage`, `cache` (owned by `maynard`)
2. **Docker container** — Idempotent check via `docker ps -a`; runs `qdrant/qdrant:latest` with port mapping `6333:6333` and volume mount
3. **Python venv** — Created at `/opt/raphael-rag/venv`
4. **Pip install** — `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`
5. **Server script** — Writes `server.py` inline via `ansible.builtin.copy`

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (FastAPI sidecar)
  │  embed → 384-dim vector
  │  upsert/query via qdrant-client
  ▼
agx-orin:6333 (Qdrant Docker)
  │  cosine similarity search
  ▼
results returned to caller
```

### Key Configuration Values

| Setting | Value |
|---------|-------|
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |
| Batch size (sync) | 15 documents |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` |

### Systemd & Process Management

- **Qdrant** — Managed by Docker's `--restart unless-stopped` policy
- **RAG sidecar** — Deployed as a systemd service (`raphael-rag.service`) per the playbook's "Configure raphael-rag syst" task, running Uvicorn on port `8002` under user `maynard`

### Pruning Note

The legacy `deploy_rag.yml` (targeting `orin-nano`) and `migrate-tier0-to-orin-nano.yml` are no longer the active deployment path. All RAG services now run exclusively on `agx-orin` (`192.168.1.128`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:16 AM EST.*
