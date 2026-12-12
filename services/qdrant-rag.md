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

The sidecar (`server.py`) is a Python FastAPI application served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional `deleted` paths and a `reset` flag). It chunks each document into overlapping passages (512 tokens, 150 overlap), embeds them using the `BAAI/bge-small-en-v1.5` model via **FastEmbed**, and upserts the resulting vectors into Qdrant. Deleted document paths are removed from the collection via `FilterSelector`.
- **`POST /search`** — Accepts a query string, optional filters (`source`, `status`, `project`, `target_hw`), and a `limit`. It prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a cosine-similarity search against Qdrant, returning the top-K matching passages.

The sidecar connects to Qdrant at `http://localhost:6333` (same host).

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed or new files.
5. **Sends deleted paths** for files that no longer exist (incremental cleanup).
6. **POSTs** the delta to `http://192.168.1.128:8002/index`.

Recent commits added OtterWiki to the sync scope and ensured deleted document paths are sent during incremental syncs.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The canonical playbook is **`deploy-orin-rag.yml`** targeting `hosts: agx-orin`:

1. Creates directory structure under `/opt/raphael-rag/` (owned by `maynard`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and persistent volume mount.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ Reads ~/homelab-iac, ~/lab-runner (local)
  ├─ SSHs to WIKI_HOST → reads OtterWiki .md files
  │
  ├─ SHA-256 diff → POST /index (delta docs + deleted paths)
  │         ↓
  │   agx-orin:8002 (Raphael-RAG sidecar)
  │         │
  │         ├─ Chunks text (512 tokens, 150 overlap)
  │         ├─ Embeds via FastEmbed (bge-small-en-v1.5, 384-dim)
  │         ├─ Upserts vectors → localhost:6333 (Qdrant)
  │         └─ Deletes stale vectors via FilterSelector
  │
  └─ At inference time:
      Raphael calls POST /search on agx-orin:8002
            │
            ├─ Embeds query with BGE prefix
            ├─ Cosine search in Qdrant collection
            └─ Returns top-K relevant passages
```

### Key Configuration (from `config.py`)

| Setting | Value |
|---------|-------|
| `RAG_URL` | `http://192.168.1.128:8002` |
| `ORIN_HOST` | `192.168.1.128` |
| `WIKI_HOST` | `192.168.1.116` (orin-nano) |

### Embedding Model Details

- **Model:** `BAAI/bge-small-en-v1.5`
- **Dimensions:** 384
- **Distance metric:** Cosine similarity
- **Query prefix:** `"Represent this sentence for searching relevant passages: "`
- **Cache path:** `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:05 AM EST.*
