# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG (Retrieval-Augmented Generation) stack gives the LLM semantic memory over the homelab. It consists of two tightly coupled components: a **Qdrant** vector database that stores and retrieves high-dimensional embeddings, and a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions like "what port does Qdrant run on?" by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories.

---

## What Is Installed & Configured

| Component | Host | Port | Storage Path |
|-----------|------|------|--------------|
| Qdrant Vector DB | `agx-orin` (`192.168.1.128`) | `6333` | `/opt/raphael-rag/qdrant_storage` |
| Raphael-RAG Sidecar | `agx-orin` (`192.168.1.128`) | `8002` | `/opt/raphael-rag/server.py` |
| Embedding Model Cache | `agx-orin` (`192.168.1.128`) | — | `/opt/raphael-rag/cache` |
| Python venv | `agx-orin` (`192.168.1.128`) | — | `/opt/raphael-rag/venv` |
| Sync Client (`sync_rag.py`) | ai-master | — | `~/.cache/raphael_rag_hashes.json` |

> **Note:** The original wiki page listed the Orin Nano (`192.168.1.116`) as the RAG host. The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`, and `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). The Orin Nano migration playbook (`migrate-tier0-to-orin-nano.yml`) exists but the primary deployment playbook remains AGX Orin.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container (`raphael-qdrant`) with `--restart unless-stopped`. It stores 384-dimensional vectors using cosine distance in a collection called `homelab_knowledge`. All data persists to the host NVMe at `/opt/raphael-rag/qdrant_storage`, mounted into the container at `/qdrant/storage`.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` array with `source`, `path`, `text` fields). Each document is embedded using the `BAAI/bge-small-en-v1.5` model via `fastembed`, then upserted into Qdrant as `PointStruct` objects with SHA-256-based deterministic IDs for deduplication. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Accepts a query string and optional filters (`source`, `status`, `project`, `target_hw`). The query is prefixed with `"query: "` before embedding, then a `query_points` call retrieves the top-K most similar chunks with their payloads (score, source, path, text).

The embedding model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`), so the model is downloaded once and reused across restarts.

### Sync Client (`sync_rag.py`)

A Python tool invoked by Raphael's orchestrator. It:

1. Walks `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files
2. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
3. Computes SHA-256 hashes and compares against `~/.cache/raphael_rag_hashes.json`
4. Sends only changed/new files to the RAG server in batches of 15 via `POST /index`
5. Updates the local hash cache on success

This incremental sync means a full re-index only happens on `--reset`, while normal runs touch only modified files.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `deploy-orin-rag.yml`

Targets `hosts: agx-orin` with `become: true`. Provisioning sequence:

1. **Directories** — Creates `/opt/raphael-rag`, `/opt/raphael-rag/qdrant_storage`, `/opt/raphael-rag/cache` (owned by `maynard`)
2. **Docker container** — Runs `qdrant/qdrant:latest` with port mapping `6333:6333` and volume mount for persistent storage; idempotent (checks if container exists before creating)
3. **Python venv** — Creates isolated virtualenv at `/opt/raphael-rag/venv`
4. **Pip dependencies** — Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`
5. **Server script** — Writes `server.py` to `/opt/raphael-rag/server.py` (mode `0644`)
6. **Systemd unit** — Configures `raphael-rag.service` to run Uvicorn on port `8002`

### Incremental Updates: `deploy_rag.yml`

A lighter playbook targeting `hosts: orin-nano` that copies an updated `server.py` from `files/raphael-rag/` and restarts `raphael-rag.service` via a systemd handler.

### Data Flow

```
sync_rag.py (ai-master)
  → POST /index (batches of 15 docs)
    → agx-orin:8002 (FastAPI sidecar)
      → fastembed (BAAI/bge-small-en-v1.5, 384-dim)
      → Qdrant upsert (localhost:6333)
        → /opt/raphael-rag/qdrant_storage (NVMe)
```

Search queries follow the reverse path: the orchestrator calls `POST /search` on port `8002`, which queries Qdrant and returns ranked chunks with source attribution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:24 AM EST.*
