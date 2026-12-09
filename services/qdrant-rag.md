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

### Raphael-RAG FastAPI Sidecar

A Python FastAPI app (`server.py`) served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (source, path, text), embeds each chunk using the `BAAI/bge-small-en-v1.5` model via FastEmbed, and upserts the resulting 384-dim vectors into Qdrant. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Takes a natural-language query, embeds it with a `"query: "` prefix, runs a cosine-similarity search against Qdrant, and returns the top hits with score, source, path, and text payload.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The FastEmbed model cache lives at `/opt/raphael-rag/cache` to avoid re-downloading on restart.

### Sync Client (`sync_rag.py`)

A tool registered in the lab-runner toolchain. It:

1. Walks `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 digest per file and compares against `~/.cache/raphael_rag_hashes.json`.
3. Sends only changed files in batches of 15 to `POST {RAG_URL}/index`.
4. Updates the local hash cache on success.

This makes sync **incremental**—only modified or new files are re-embedded.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible (`deploy-orin-rag.yml`)

The playbook targets `hosts: agx-orin` and performs these steps:

1. **Create directories** — `/opt/raphael-rag`, `qdrant_storage/`, `cache/` (owned by `maynard`).
2. **Launch Qdrant container** — Idempotent Docker run with port `6333:6333` and NVMe bind-mount.
3. **Create Python venv** — `/opt/raphael-rag/venv`.
4. **Install dependencies** — `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
5. **Write `server.py`** — Inline content copied to `/opt/raphael-rag/server.py`.
6. **Configure systemd** — A `raphael-rag.service` unit runs the Uvicorn server on port `8002`.

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (FastAPI sidecar)
  │  embed → 384-dim vector (bge-small-en-v1.5)
  │  upsert via qdrant-client
  ▼
agx-orin:6333 (Qdrant Docker)
  │  stores vectors in homelab_knowledge collection
  ▼
agx-orin:8002 (search endpoint)
  │  query → embed → cosine search → top-k results
  ▼
ai-master (Raphael LLM context)
```

### Key Configuration

- **`RAG_URL`** in `config.py`: `http://192.168.1.128:8002`
- **Collection**: `homelab_knowledge` (384-dim, cosine distance)
- **Embedding model**: `BAAI/bge-small-en-v1.5` (cached at `/opt/raphael-rag/cache`)
- **Batch size**: 15 documents per HTTP request
- **Allowed extensions**: `.md`, `.yaml`, `.yml`, `.py`
- **Excluded paths**: `inventory.json`, `static/sw.js`, plus directory-level skips

### Superseded Deployments

The legacy `deploy_rag.yml` and `migrate-tier0-to-orin-nano.yml` playbooks targeted `orin-nano` (`192.168.1.116`). These are no longer active—the RAG stack runs exclusively on `agx-orin`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:35 PM EST.*
