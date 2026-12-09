# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG stack gives the LLM semantic memory over the homelab. It pairs a **Qdrant** vector database (Docker container) with a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories.

---

## What Is Installed & Configured

| Component | Host (`IP`) | Port |
|-----------|-------------|------|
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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` so vectors survive container restarts.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` list with `source`, `path`, `text` fields). Each document is embedded using the `BAAI/bge-small-en-v1.5` model via FastEmbed, then upserted into Qdrant as a `PointStruct` with the original text and metadata stored in the payload. Supports a `reset` flag to wipe the collection before indexing.
- **`POST /search`** — Accepts a query string and optional filters (`source`, `status`, `project`, `target_hw`). The query is prefixed with `"query: "` and embedded, then a `query_points` call retrieves the top-K nearest vectors (default limit 5). Returns scored results with `source`, `path`, and `text` for each hit.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The embedding model cache lives at `/opt/raphael-rag/cache` via the `FASTEMBED_CACHE_PATH` environment variable.

### Sync Client (`sync_rag.py`)

A tool registered on ai-master that orchestrates incremental indexing. It:

1. Walks `~/homelab-iac` and `~/lab-runner`, collecting all `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 digest (first 16 hex chars) of each file's text content.
3. Compares against `~/.cache/raphael_rag_hashes.json` to identify changed files.
4. POSTs changed documents in batches of 15 to `{RAG_URL}/index`.
5. Updates the hash cache on success.

This means only modified files are re-embedded and re-indexed—full re-indexing is rare.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `deploy-orin-rag.yml`

| Step | Action |
|------|--------|
| 1 | Creates `/opt/raphael-rag`, `qdrant_storage`, `cache` dirs (owner `maynard`) |
| 2 | Runs `docker run` for `qdrant/qdrant:latest` (idempotent check) |
| 3 | Creates Python venv at `/opt/raphael-rag/venv` |
| 4 | Installs `fastapi`, `uvicorn`, `qdrant-client`, `fastembed` |
| 5 | Writes `server.py` inline via `ansible.builtin.copy` |
| 6 | Configures systemd service for the RAG sidecar |

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (FastAPI sidecar)
  │  embed via FastEmbed (bge-small-en-v1.5, 384-dim)
  │  upsert via qdrant-client
  ▼
agx-orin:6333 (Qdrant Docker container)
  │  stores vectors + payload in /opt/raphael-rag/qdrant_storage
  ▼
agx-orin:8002 (search endpoint)
  │  embed query → query_points → scored results
  ▼
ai-master (Raphael LLM context)
```

### Key Configuration

- **`config.py`**: `RAG_URL = os.getenv("RAG_URL", "http://192.168.1.128:8002")`
- **Collection**: `homelab_knowledge` (384-dim, cosine distance)
- **Embedding model**: `BAAI/bge-small-en-v1.5` (cached at `/opt/raphael-rag/cache`)
- **Batch size**: 15 documents per HTTP POST
- **Skip list**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Allowed extensions**: `.md`, `.yaml`, `.yml`, `.py`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:41 PM EST.*
