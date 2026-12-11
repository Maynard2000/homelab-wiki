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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container for persistence across restarts.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application served via Uvicorn on port `8002`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional `deleted` list and `reset` flag), chunks them, generates embeddings via **FastEmbed** using the `BAAI/bge-small-en-v1.5` model, and upserts vectors into Qdrant.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit` (default 5). It embeds the query (prefixed with `"Represent this sentence for searching relevant passages: "`), performs a cosine-similarity search in Qdrant, and returns the top-k matching chunks.

The sidecar also provides a `GET /health` endpoint for liveness checks.

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline. It:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed or new files.
5. **Detects deletions** by diffing stale keys (present in previous hash cache but absent from current collection).
6. **POSTs** the delta (new/changed docs + deleted paths) to `RAG_URL/index` on `agx-orin:8002`.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `hosts: agx-orin`) performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (including `qdrant_storage` and `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount for persistent storage.
3. Creates a Python virtualenv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ Reads ~/homelab-iac/**/*.md,*.yaml,*.yml,*.py
  ├─ Reads ~/lab-runner/**/*.md,*.yaml,*.yml,*.py
  ├─ SSH → WIKI_HOST → reads /opt/otterwiki/app-data/repository/**/*.md
  │
  ├─ SHA-256 diff against ~/.cache/raphael_rag_hashes.json
  │
  └─ POST http://192.168.1.128:8002/index
       │
       ▼
  agx-orin:8002 (Raphael-RAG Sidecar)
       │
       ├─ Chunks documents (500 tokens, 150 overlap)
       ├─ Embeds via FastEmbed (bge-small-en-v1.5, 384-dim)
       └─ Upserts vectors → localhost:6333 (Qdrant)
       
  Inference time:
  Raphael calls POST http://192.168.1.128:8002/search
       │
       ├─ Embeds query with BGE prefix
       ├─ Cosine similarity search in Qdrant
       └─ Returns top-k chunks → injected into LLM prompt
```

### Key Ports & Connections

- **`agx-orin:6333`** — Qdrant REST API (internal; sidecar connects via `localhost:6333`)
- **`agx-orin:8002`** — Raphael-RAG FastAPI sidecar (external; called by `ai-master` and inference tools)
- **`ai-master` → `agx-orin:8002`** — Index sync and search requests over LAN

### Recent Changes (from Git)

- **OtterWiki inclusion**: `sync_rag.py` now collects wiki docs via SSH and includes them in every sync cycle.
- **Deleted document handling**: The sync client sends deleted file paths to the sidecar, which removes stale vectors from Qdrant.
- **Incremental sync**: SHA-256 hash comparison ensures only changed files are re-embedded, reducing GPU/CPU load on `agx-orin`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:07 PM EST.*
