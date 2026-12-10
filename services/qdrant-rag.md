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

- **`POST /index`** — Accepts a batch of documents (`docs` array with `source`, `path`, `text` fields). Chunks each document, generates embeddings via `BAAI/bge-small-en-v1.5` (FastEmbed), and upserts vectors into Qdrant. Supports a `reset: true` flag to wipe the collection before re-indexing.
- **`POST /search`** — Accepts a `query` string and optional `limit`. Embeds the query, runs `query_points` against the `homelab_knowledge` collection, and returns scored results with `source`, `path`, and `text` payloads.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The FastEmbed model cache lives at `/opt/raphael-rag/cache` to avoid re-downloading on restart.

### Sync Client (`sync_rag.py`)

A Python tool running on **ai-master** that orchestrates incremental indexing:

1. Walks `~/homelab-iac` and `~/lab-runner`, collecting all `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 digest (first 16 chars) of each file's text.
3. Compares against `~/.cache/raphael_rag_hashes.json` to identify changed files.
4. POSTs changed docs in batches of 15 to `http://192.168.1.128:8002/index`.
5. Updates the local hash cache on success.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `hosts: agx-orin`) performs:

1. **Directory creation** — Creates `/opt/raphael-rag`, `qdrant_storage`, and `cache` owned by `maynard`.
2. **Docker container** — Runs `qdrant/qdrant:latest` with port mapping `6333:6333` and volume mount for persistence. Idempotent: checks if container exists before creating.
3. **Python venv** — Creates `/opt/raphael-rag/venv` and installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
4. **Server source** — Writes `server.py` inline via `ansible.builtin.copy`.
5. **Systemd unit** — Configures `raphael-rag.service` to run the Uvicorn server on port `8002`.

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (Raphael-RAG sidecar)
  │  embed → upsert vectors
  ▼
agx-orin:6333 (Qdrant Docker)
  │  stores 384-dim vectors
  ▼
agx-orin:8002 (search endpoint)
  │  query → cosine similarity → top-k results
  ▼
ai-master (Raphael inference)
```

### Key Ports

- **`6333`** — Qdrant REST API (internal + host-mapped)
- **`8002`** — Raphael-RAG FastAPI sidecar (index + search)

### Configuration Defaults (`config.py`)

- `ORIN_HOST` = `192.168.1.128`
- `RAG_URL` = `http://192.168.1.128:8002`

The sync client resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for human-readable output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:19 AM EST.*
