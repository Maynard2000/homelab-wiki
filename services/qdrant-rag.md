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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` for persistence across restarts.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` list with `source`, `path`, `text` fields). Each document is embedded using the `BAAI/bge-small-en-v1.5` model via FastEmbed, then upserted into Qdrant as a `PointStruct` with the original text and metadata stored in the payload. Supports a `reset` flag to wipe the collection before indexing.
- **`POST /search`** — Accepts a query string and optional filters (`source`, `status`, `project`, `target_hw`). The query is prefixed with `"query: "` and embedded, then a cosine-similarity search runs against Qdrant. Returns the top results with `score`, `source`, `path`, and `text`.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The embedding model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Sync Client (`sync_rag.py`)

A tool registered in the lab-runner tool registry. It performs **incremental sync** by:

1. Walking `~/homelab-iac` and `~/lab-runner` for allowed file extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. Computing a SHA-256 digest (first 16 chars) of each file's text content.
3. Comparing against `~/.cache/raphael_rag_hashes.json` to identify changed files only.
4. POSTing changed docs in batches of 15 to `{RAG_URL}/index`.
5. Updating the hash cache on success.

Supports a `reset=True` flag for full re-index.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` targets `hosts: agx-orin` and performs these steps:

1. **Create directories** — `/opt/raphael-rag`, `qdrant_storage/`, `cache/` owned by `maynard`.
2. **Launch Qdrant container** — Idempotent check via `docker ps`; runs `qdrant/qdrant:latest` with port mapping `6333:6333` and volume mount.
3. **Create Python venv** — At `/opt/raphael-rag/venv`.
4. **Install dependencies** — `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
5. **Write `server.py`** — Inline content copied to `/opt/raphael-rag/server.py`.
6. **Configure systemd** — A `raphael-rag.service` unit runs the Uvicorn server.

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (FastAPI sidecar)
  │  embed → 384-dim vector
  │  upsert via qdrant-client
  ▼
agx-orin:6333 (Qdrant Docker)
  │  cosine similarity search
  ▼
agx-orin:8002 (returns scored results)
```

### Key Configuration

- **`config.py`** sets `RAG_URL = f"http://{ORIN_HOST}:8002"` where `ORIN_HOST` defaults to `192.168.1.128`.
- **Embedding model:** `BAAI/bge-small-en-v1.5` (384 dimensions, cached locally).
- **Collection:** `homelab_knowledge` — auto-created on first server start if missing.
- **Batch size:** 15 documents per HTTP POST from the sync client.
- **Timeout:** 30 seconds per batch request.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:22 AM EST.*
