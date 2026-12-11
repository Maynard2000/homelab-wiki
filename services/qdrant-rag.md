# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG stack gives the LLM semantic memory over the homelab. It pairs a **Qdrant** vector database (Docker container) with a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac`, `lab-runner`, and **OtterWiki** repositories.

---

## What Is Installed & Configured

| Component | Host (`IP`) | Port |
|---------|-------------|------|
| Qdrant Vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Raphael-RAG Sidecar | `agx-orin` (`192.168.1.128`) | `8002` |
| Sync Client (`sync_rag.py`) | `ai-master` | — |

**Storage paths on `agx-orin`:**

- `/opt/raphael-rag/qdrant_storage` — Qdrant persistent volume
- `/opt/raphael-rag/server.py` — FastAPI sidecar source
- `/opt/raphael-rag/cache` — FastEmbed model cache
- `/opt/raphael-rag/venv` — Python virtualenv

**Client-side cache on `ai-master`:**

- `~/.cache/raphael_rag_hashes.json` — SHA-256 hash map for incremental sync

> **Note:** The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`. `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). Legacy playbooks (`deploy_rag.yml`, `migrate-tier0-to-orin-nano.yml`) targeting `orin-nano` are superseded.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container, ensuring vectors survive restarts.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional `deleted` list and `reset` flag), chunks them, embeds each chunk using the `BAAI/bge-small-en-v1.5` model via **FastEmbed**, and upserts the resulting 384-dim vectors into Qdrant.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit`. It embeds the query (prefixed with `"Represent this sentence for searching relevant passages: "` per BGE convention), performs a cosine-similarity search in Qdrant, and returns the top-k matching chunks.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). On startup it calls `ensure_collection()` to create the `homelab_knowledge` collection if it doesn't already exist.

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST`, reading `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed/new files (incremental sync).
5. **Detects deletions** — stale keys in the hash cache that no longer exist on disk are sent as `deleted` items.
6. **POSTs** the payload to `http://192.168.1.128:8002/index`.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `hosts: agx-orin`) performs:

1. Creates directory structure under `/opt/raphael-rag/` (owned by `maynard`).
2. Runs the Qdrant Docker container (idempotent — checks if `raphael-qdrant` already exists).
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ reads ~/homelab-iac/**/*.md|yaml|py
  ├─ reads ~/lab-runner/**/*.md|yaml|py
  ├─ SSH → WIKI_HOST → reads OtterWiki *.md
  │
  └─ POST http://192.168.1.128:8002/index
        │
        ▼
  agx-orin: Raphael-RAG (port 8002)
        │
        ├─ chunks text (512 tokens, 150 overlap)
        ├─ embeds via FastEmbed (BAAI/bge-small-en-v1.5, 384-dim)
        └─ upserts → Qdrant (localhost:6333)
                        │
                        ▼
              /opt/raphael-rag/qdrant_storage (NVMe)
```

### Runtime Invocation

During inference, Raphael's harness calls `rag_search` which hits `POST http://192.168.1.128:8002/search` with the user query. The sidecar returns the top matching chunks, which are injected into the LLM prompt as grounding context.

### Key Configuration Values

- **`RAG_URL`** — `http://192.168.1.128:8002` (set in `config.py` via `ORIN_HOST`)
- **`WIKI_HOST`** — defaults to `ORIN_NANO_HOST` (`192.168.1.116`)
- **Collection name** — `homelab_knowledge`
- **Embedding model** — `BAAI/bge-small-en-v1.5` (384 dimensions, cosine distance)
- **Chunk size** — 512 tokens with 150-token overlap
- **Query prefix** — `"Represent this sentence for searching relevant passages: "` (required by BGE models for asymmetric retrieval)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs from Qdrant, inject into LLM prompt for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:04 AM EST.*
