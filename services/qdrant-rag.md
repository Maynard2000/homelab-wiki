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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` for persistence across restarts.

### Raphael-RAG Sidecar (`server.py`)

A FastAPI application served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (`DocItem` objects with `source`, `path`, `text`, and optional `metadata`), plus a `deleted` list (`DeletedItem` with `source` and `path`) and a `reset` flag. It chunks text into overlapping passages (150-token overlap), embeds each passage using the `BAAI/bge-small-en-v1.5` model via **FastEmbed**, and upserts the resulting vectors into Qdrant. Deleted paths are removed from the collection via `FilterSelector`.
- **`POST /search`** — Accepts a `SearchReq` (query string, `limit`, optional `source`/`status`/`project`/`target_hw` filters). It prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, performs a cosine-similarity search in Qdrant, and returns the top-k matching passages.

The sidecar calls `ensure_collection()` at startup to create `homelab_knowledge` if it doesn't already exist.

### Sync Client (`sync_rag.py`)

A Python tool running on `ai-master` that orchestrates the indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts** sensitive content via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify changed or new files.
5. **Detects deletions** — stale keys in the hash cache that no longer exist on disk are sent as `deleted` items.
6. **POSTs** the payload to `{RAG_URL}/index` on `agx-orin:8002`.

Recent commits added OtterWiki as a sync source and ensured deleted document paths are sent during incremental syncs, keeping the vector index clean.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The `deploy-orin-rag.yml` playbook (targeting `agx-orin`) performs these steps:

1. Creates `/opt/raphael-rag/`, `qdrant_storage/`, and `cache/` directories.
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow

```
ai-master (sync_rag.py)
  │
  ├─ Reads homelab-iac, lab-runner locally
  ├─ SSHs to WIKI_HOST for OtterWiki .md files
  │
  ▼
POST http://192.168.1.128:8002/index
  │
  ▼
agx-orin: Raphael-RAG Sidecar
  ├─ Chunks & embeds via FastEmbed (BAAI/bge-small-en-v1.5)
  ├─ Upserts vectors → Qdrant (localhost:6333)
  │
  ▼
POST http://192.168.1.128:8002/search
  ├─ Embeds query, cosine search in Qdrant
  └─ Returns top-k passages to caller
```

### Key Configuration

- `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`
- `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`)
- `HASH_CACHE` path: `~/.cache/raphael_rag_hashes.json`
- Embedding model: `BAAI/bge-small-en-v1.5` (384-dim, cached at `/opt/raphael-rag/cache`)
- Collection: `homelab_knowledge` with cosine distance

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant document chunks before generating an answer, grounding the LLM in real homelab data instead of hallucinating. |
| **API** | Application Programming Interface | The HTTP interface (`/index`, `/search`) that lets `sync_rag.py` and Raphael's tool-calling layer communicate with the RAG sidecar. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:26 PM EST.*
