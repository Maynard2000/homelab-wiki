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

> **Note:** The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`. `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). A legacy `deploy_rag.yml` targeting `orin-nano` and a `migrate-tier0-to-orin-nano.yml` playbook exist but the primary deployment remains on AGX Orin.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` for persistence across restarts.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` list + optional `reset` flag). Each document is embedded using the `BAAI/bge-small-en-v1.5` model via FastEmbed, then upserted into Qdrant as `PointStruct` objects with `source`, `path`, and `text` in the payload. Returns the count of upserted points.
- **`POST /search`** — Accepts a query string and optional filters (`source`, `status`, `project`, `target_hw`). The query is prefixed with `"query: "` and embedded, then a `query_points` call retrieves the top-K nearest vectors with payloads. Returns scored results with source, path, and text.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). The embedding model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Sync Client (`sync_rag.py`)

A Python tool registered as `sync_rag` in the orchestrator. It:

1. Walks `~/homelab-iac` and `~/lab-runner`, collecting files with allowed extensions (`.md`, `.yaml`, `.yml`, `.py`).
2. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
3. Computes a SHA-256 digest (first 16 chars) per file and compares against `~/.cache/raphael_rag_hashes.json`.
4. Sends only changed files in batches of 15 to `POST {RAG_URL}/index`.
5. Updates the local hash cache on success.

This makes sync idempotent and incremental—unchanged files are never re-embedded.

---

## How It Is Deployed & Wired Together

### Deployment Playbook: `deploy-orin-rag.yml`

| Step | Action |
|------|--------|
| 1 | Create directories under `/opt/raphael-rag` (owned by `maynard`) |
| 2 | Run `qdrant/qdrant:latest` Docker container (idempotent check) |
| 3 | Create Python venv at `/opt/raphael-rag/venv` |
| 4 | Install `fastapi`, `uvicorn`, `qdrant-client`, `fastembed` |
| 5 | Write `server.py` to `/opt/raphael-rag/server.py` |
| 6 | Configure systemd service for the sidecar |

### Data Flow

```
ai-master (sync_rag.py)
  │  POST /index (batches of 15 docs)
  ▼
agx-orin:8002 (Raphael-RAG sidecar)
  │  embed → upsert
  ▼
agx-orin:6333 (Qdrant, localhost)
  │  query_points
  ▼
agx-orin:8002 (search results)
```

### Key Ports

- **6333** — Qdrant HTTP API (Docker, `agx-orin`)
- **8002** — Raphael-RAG FastAPI sidecar (`agx-orin`)

### Configuration Reference

`config.py` sets `RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")` where `ORIN_HOST` defaults to `192.168.1.128`. The sync client imports this directly, so any environment override propagates automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:11 AM EST.*
