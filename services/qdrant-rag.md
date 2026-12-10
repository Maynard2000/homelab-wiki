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

A FastAPI application deployed to `/opt/raphael-rag/server.py` and served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` array with `source`, `path`, `text` fields). Chunks each document, generates embeddings via `FastEmbed` using the `BAAI/bge-small-en-v1.5` model (384-dim), and upserts vectors into Qdrant. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Accepts a query string and optional filters (`source`, `status`, `project`, `target_hw`). Embeds the query, runs a cosine-similarity search against Qdrant, and returns the top-k results with `score`, `source`, `path`, and `text` payload.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The `FASTEMBED_CACHE_PATH` environment variable points to `/opt/raphael-rag/cache` so the embedding model is downloaded once and reused.

### Sync Client (`sync_rag.py`)

Runs on **ai-master** as a Raphael tool (`TOOL_NAME = "sync_rag"`). It performs incremental indexing:

1. Walks `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 hash (first 16 chars) of each file's text content.
3. Compares against `~/.cache/raphael_rag_hashes.json` — only changed or new files are sent.
4. POSTs batches of 15 documents to `http://192.168.1.128:8002/index`.
5. Updates the local hash cache on success.

A `reset=True` flag forces a full re-index (sends `reset: true` on the first batch).

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` targets `hosts: agx-orin` and performs these steps:

1. **Create directories** — `/opt/raphael-rag`, `qdrant_storage/`, `cache/` (owned by `maynard`).
2. **Launch Qdrant container** — Idempotent check via `docker ps`; runs `qdrant/qdrant:latest` with port mapping `6333:6333` and volume mount.
3. **Create Python venv** — `/opt/raphael-rag/venv`.
4. **Install pip packages** — `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
5. **Write `server.py`** — Inline content block with the full FastAPI application.
6. **Configure systemd** — A `raphael-rag.service` unit is created to run the Uvicorn server on port `8002`.

### Data Flow Diagram

```
ai-master                          agx-orin (192.168.1.128)
┌─────────────────┐               ┌──────────────────────────┐
│  sync_rag.py    │──POST /index──▶  Raphael-RAG (:8002)     │
│  (hash cache)   │               │  FastEmbed bge-small     │
│                 │──POST /search─▶│       │                  │
└─────────────────┘               │       ▼ localhost:6333   │
                                  │  Qdrant (Docker)         │
                                  │  homelab_knowledge coll  │
                                  │  384-dim, cosine dist    │
                                  └──────────────────────────┘
```

### Key Ports

- **`6333`** — Qdrant REST API (internal + host-mapped)
- **`8002`** — Raphael-RAG FastAPI sidecar (Uvicorn)

### Configuration Defaults (`config.py`)

- `ORIN_HOST` = `192.168.1.128`
- `RAG_URL` = `http://192.168.1.128:8002`

The sync client resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for a human-readable hostname.

---

## Superseded Deployments

The following legacy playbooks are **no longer active**:

- `deploy_rag.yml` — targeted `orin-nano`, copied `server.py` from a local file path
- `migrate-tier0-to-orin-nano.yml` — bundled RAG with STT/TTS on `orin-nano`

All RAG traffic now routes exclusively to `agx-orin` (`192.168.1.128`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:41 AM EST.*
