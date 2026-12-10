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

- **`POST /index`** — Accepts a batch of documents (source, path, text), chunks them with ~150-token overlap, embeds each passage via `BAAI/bge-small-en-v1.5` (FastEmbed), and upserts the resulting vectors into Qdrant. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Embeds the query string, runs a cosine-similarity search against `homelab_knowledge`, and returns scored results with source path and text payload.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The `FASTEMBED_CACHE_PATH` env var points to `/opt/raphael-rag/cache` so the embedding model is downloaded once and reused.

### Sync Client (`sync_rag.py`)

Runs on **ai-master** as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Walks `~/homelab-iac` and `~/lab-runner` for allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
2. Computes a SHA-256 digest per file and compares against `~/.cache/raphael_rag_hashes.json`.
3. Sends only changed files in batches of 15 to `POST {RAG_URL}/index`.
4. Updates the local hash cache on success.

This makes syncs incremental—unchanged files are never re-embedded.

---

## How It Is Deployed & Wired Together

### Deployment Playbook

The canonical playbook is **`deploy-orin-rag.yml`** (`hosts: agx-orin`, `become: true`). Key tasks:

1. **Create directories** — `/opt/raphael-rag`, `qdrant_storage/`, `cache/` owned by `maynard`.
2. **Run Qdrant container** — Idempotent shell task checks if `raphael-qdrant` exists; if not, runs `docker run -d --name raphael-qdrant --restart unless-stopped -p 6333:6333 -v /opt/raphael-rag/qdrant_storage:/qdrant/storage qdrant/qdrant:latest`.
3. **Create Python venv** — `/opt/raphael-rag/venv` with `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
4. **Write `server.py`** — Inline content copied to `/opt/raphael-rag/server.py`.
5. **Configure systemd** — A `raphael-rag.service` unit is created to run the Uvicorn server on port `8002`.

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index  (batches of 15 docs)
  ▼
agx-orin:8002 (Raphael-RAG FastAPI)
  │  embed → upsert vectors
  ▼
agx-orin:6333 (Qdrant Docker)
  │  stores 384-dim vectors in homelab_knowledge
  ▼
agx-orin:8002 (Raphael-RAG FastAPI)
  │  POST /search → cosine query → scored results
  ▼
ai-master (Raphael LLM tool call)
```

### Configuration Reference

| Setting | Value |
|---------|-------|
| `RAG_URL` (config.py) | `http://192.168.1.128:8002` |
| Qdrant collection | `homelab_knowledge` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Chunk overlap | ~150 tokens |
| Batch size (sync) | 15 documents |

### Superseded Deployments

- `deploy_rag.yml` — targeted `orin-nano`; now inactive.
- `migrate-tier0-to-orin-nano.yml` — bundled RAG with multimodal on `orin-nano`; superseded by the AGX Orin deployment.

The README still references `orin-nano:8002` in its architecture description, but the live configuration in `config.py` and the canonical playbook both point to `agx-orin` (`192.168.1.128`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:18 PM EST.*
