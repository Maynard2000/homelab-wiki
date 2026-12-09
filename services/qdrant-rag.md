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

- **`POST /index`** — Accepts a batch of documents (source, path, text), embeds each chunk using the `BAAI/bge-small-en-v1.5` model via FastEmbed, and upserts the resulting 384-dim vectors into Qdrant. Supports a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Embeds the query string (prefixed with `"query: "`), runs a cosine-similarity search against `homelab_knowledge`, and returns the top hits with score, source, path, and text payload.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The FastEmbed model cache lives at `/opt/raphael-rag/cache` to avoid re-downloading on restarts.

### Sync Client (`sync_rag.py`)

A Python tool registered as the `sync_rag` tool in the orchestrator. It:

1. Walks `~/homelab-iac` and `~/lab-runner` for `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`).
2. Computes a SHA-256 digest per file and compares against `~/.cache/raphael_rag_hashes.json`.
3. Sends only changed files in batches of 15 to `POST /index` on the RAG sidecar.
4. Updates the local hash cache on success.

This makes sync **incremental**—only modified or new files are re-indexed.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (target: `agx-orin`) performs these steps:

1. **Create directories** — `/opt/raphael-rag`, `qdrant_storage`, `cache` (owned by `maynard`).
2. **Launch Qdrant container** — `docker run -d --name raphael-qdrant --restart unless-stopped -p 6333:6333 -v /opt/raphael-rag/qdrant_storage:/qdrant/storage qdrant/qdrant:latest`.
3. **Create Python venv** — `/opt/raphael-rag/venv` with `fastapi`, `uvicorn`, `qdrant-client`, `fastembed`.
4. **Write `server.py`** — Inline content copied to `/opt/raphael-rag/server.py`.
5. **Configure systemd** — A `raphael-rag.service` unit runs Uvicorn on port `8002`.

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (Raphael-RAG FastAPI)
  │  embed → 384-dim vector
  │  upsert via qdrant-client
  ▼
agx-orin:6333 (Qdrant Docker)
  │  stores vectors in homelab_knowledge
  ▼
agx-orin:8002 (search endpoint)
  │  query → cosine top-k
  ▼
ai-master (orchestrator tool result)
```

### Key Ports

- **6333** — Qdrant REST/gRPC API (internal + host-mapped)
- **8002** — Raphael-RAG FastAPI sidecar (Uvicorn)

### Configuration Defaults

From `config.py`:

- `ORIN_HOST` = `192.168.1.128`
- `RAG_URL` = `http://192.168.1.128:8002`

The sync client resolves the RAG node label by cross-referencing `lab-runner/inventory.json` for a human-readable hostname.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:28 AM EST.*
