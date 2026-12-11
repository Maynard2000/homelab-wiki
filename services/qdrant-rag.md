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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container, so all vector data persists on the AGX Orin's local NVMe across restarts.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application running inside a dedicated virtualenv at `/opt/raphael-rag/venv`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional `deleted` list and `reset` flag), chunks them, generates embeddings via **FastEmbed** using the `BAAI/bge-small-en-v1.5` model, and upserts the resulting 384-dim vectors into Qdrant.
- **`POST /search`** — Accepts a query string, embeds it (with the BGE query prefix `"Represent this sentence for searching relevant passages: "`), performs a cosine-similarity search against the `homelab_knowledge` collection, and returns the top-k matching chunks with source/path metadata.

The sidecar connects to Qdrant at `http://localhost:6333` (same host). FastEmbed model weights are cached at `/opt/raphael-rag/cache` to avoid re-downloading on every restart.

### Sync Client (`sync_rag.py`)

This runs on `ai-master` and is the tool that keeps the index fresh. It:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to only `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts** sensitive text via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** (first 16 hex chars) per document and compares against the previous hash cache at `~/.cache/raphael_rag_hashes.json`.
5. **Sends only changed or new documents** to `POST /index` on the RAG sidecar. On incremental syncs, it also sends **deleted document paths** (files that existed in the previous hash map but are now gone) so stale vectors are removed from Qdrant.
6. Supports a `--reset` flag for full re-index.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `deploy-orin-rag.yml`

The playbook targets `hosts: agx-orin` and performs these steps:

1. **Creates directories** under `/opt/raphael-rag/` (root, `qdrant_storage`, `cache`) owned by `maynard`.
2. **Runs the Qdrant Docker container** (`qdrant/qdrant:latest`) with port mapping `6333:6333` and the NVMe bind mount. Uses an idempotent check — if the container already exists, it just starts it.
3. **Creates a Python venv** at `/opt/raphael-rag/venv`.
4. **Installs pip packages**: `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`.
5. **Writes `server.py`** to `/opt/raphael-rag/server.py` with the full FastAPI application code.

### Data Flow

```
ai-master (sync_rag.py)
  │
  ├─ reads ~/homelab-iac/**/*.md,*.yaml,*.py
  ├─ reads ~/lab-runner/**/*.md,*.yaml,*.py
  ├─ SSH → WIKI_HOST → reads OtterWiki *.md files
  │
  ├─ SHA-256 diff against ~/.cache/raphael_rag_hashes.json
  │
  └─ POST http://192.168.1.128:8002/index
       │  {docs: [...], deleted: [...], reset: false}
       │
       ▼
  agx-orin:8002 (Raphael-RAG Sidecar)
       │
       ├─ chunks text (500 tokens, 150 overlap)
       ├─ embeds via FastEmbed (BAAI/bge-small-en-v1.5, 384-dim)
       │
       └─ upserts vectors → localhost:6333 (Qdrant)
            collection: homelab_knowledge
            distance: cosine
```

### Inference-Time Retrieval

During inference, Raphael calls `rag_search` against `http://192.168.1.128:8002/search` to ground answers in live playbooks and wiki documentation. Recent commits show that:

- **OOM, incident, and lesson queries** are fast-pathed directly to `rag_search` via `capability_gate`.
- **Verified lesson matches** from `docs/LESSONS.md` are prepended inline in `rag_search` results.
- **Past incident and OOM questions** are routed to RAG/tools in the capability gate.

### Key Configuration Values

From `config.py`:

- `RAG_URL` defaults to `http://192.168.1.128:8002`
- `ORIN_HOST` = `192.168.1.1

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:32 PM EST.*
