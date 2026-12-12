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

- **`POST /index`** — Accepts a batch of documents (with `source`, `path`, `text` fields), chunks them, generates embeddings via the `BAAI/bge-small-en-v1.5` model through FastEmbed, and upserts the resulting vectors into Qdrant. Also accepts a `deleted` list to remove stale vectors and a `reset` flag for full rebuilds.
- **`POST /search`** — Accepts a query string, embeds it (with the BGE query prefix `"Represent this sentence for searching relevant passages: "`), performs a cosine-similarity search against Qdrant, and returns the top-k matching chunks with optional filters by `source`, `status`, `project`, or `target_hw`.

The sidecar connects to Qdrant at `http://localhost:6333` (same host).

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, fetched via SSH from `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed or new files.
5. **Detects deletions** by comparing stale keys (present in old hash cache but absent from current collection).
6. **POSTs** the delta (new/changed docs + deleted paths) to `{RAG_URL}/index` on `agx-orin:8002`.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `hosts: agx-orin`) performs:

1. Creates directory structure under `/opt/raphael-rag/` (owned by `maynard`).
2. Launches the Qdrant Docker container with port mapping `6333:6333` and persistent volume.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ Reads ~/homelab-iac/**/*.md|yaml|py
  ├─ Reads ~/lab-runner/**/*.md|yaml|py
  ├─ SSH → WIKI_HOST → reads OtterWiki *.md
  │
  ├─ SHA-256 diff vs ~/.cache/raphael_rag_hashes.json
  │
  └─ POST http://192.168.1.128:8002/index
        │
        ▼
  agx-orin:8002 (Raphael-RAG Sidecar)
        │
        ├─ Chunks text (500 tokens, 150 overlap)
        ├─ Embeds via FastEmbed (bge-small-en-v1.5, 384-dim)
        └─ Upserts vectors → localhost:6333 (Qdrant)
        
  Inference time:
  Raphael calls POST http://192.168.1.128:8002/search
        │
        └─ Returns top-k relevant chunks → injected into LLM prompt
```

### Key Configuration

- **`RAG_URL`** in `config.py`: `http://192.168.1.128:8002`
- **`WIKI_HOST`**: defaults to `ORIN_NANO_HOST` (`192.168.1.116`)
- **Collection**: `homelab_knowledge` (384-dim, cosine distance)
- **Embedding model**: `BAAI/bge-small-en-v1.5` (cached at `/opt/raphael-rag/cache`)
- **Chunking**: 500 tokens per chunk, 150-token overlap

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| RAG | Retrieval-Augmented Generation | The entire stack — retrieves relevant docs to ground LLM answers in real homelab data |
| API | Application Programming Interface | The sidecar exposes REST endpoints (`/index`, `/search`) for programmatic access |
| DB | Database | Qdrant is a specialized database for vector storage and similarity search |
| SHA-256 | Secure Hash Algorithm 256-bit |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:32 AM EST.*
