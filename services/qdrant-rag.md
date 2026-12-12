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

Qdrant is a purpose-built vector similarity engine. Instead of matching keywords, it finds semantically similar text by comparing high-dimensional embeddings—numerical fingerprints of meaning. When Raphael needs to answer "How do I configure the PXE boot server?", Qdrant returns the chunks whose embeddings are closest (by cosine distance) to the query embedding, even if the exact words don't appear.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a lightweight FastAPI application running on port `8002` inside a dedicated Python virtualenv at `/opt/raphael-rag/venv`. It exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (with `source`, `path`, `text` fields), chunks them into overlapping passages, generates embeddings via FastEmbed, and upserts the resulting vectors into Qdrant. Also accepts a `deleted` list to remove stale vectors and a `reset` flag for full rebuilds.
- **`POST /search`** — Takes a query string, embeds it (with the BGE query prefix `"Represent this sentence for searching relevant passages: "`), queries Qdrant for the top-k most similar chunks, and returns them with source attribution.

The embedding model is **`BAAI/bge-small-en-v1.5`**, a 384-dimensional sentence-transformer optimized for retrieval tasks. FastEmbed handles model loading and inference, caching the ONNX weights in `/opt/raphael-rag/cache`.

### Sync Client (`sync_rag.py`)

This is the orchestration script that runs on `ai-master`. It:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST`, reading `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed/new files.
5. **Detects deletions** by comparing stale keys (present in previous hash cache but absent from current collection).
6. **POSTs** the delta (new/changed docs + deleted paths) to `RAG_URL/index` on `agx-orin:8002`.

Recent commits added OtterWiki inclusion (`aafa184`) and deleted-document path forwarding (`dfe0085`), ensuring the index stays in sync with the wiki and removes orphaned vectors.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The canonical playbook is **`deploy-orin-rag.yml`**, targeting `hosts: agx-orin`. It performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (root, `qdrant_storage`, `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount for persistence.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

The sidecar is started via Uvicorn (typically as a systemd service or manual launch). The Qdrant container uses Docker's `--restart unless-stopped` policy for resilience.

### Data Flow Diagram

```
ai-master (sync_rag.py)
    │
    ├─ Reads ~/homelab-iac/**/*.md,*.yaml,*.py
    ├─ Reads ~/lab-runner/**/*.md,*.yaml,*.py
    ├─ SSH → WIKI_HOST → reads OtterWiki *.md files
    │
    ├─ SHA-256 diff against ~/.cache/raphael_rag_hashes.json
    │
    └─ POST http://192.168.1.128:8002/index
            │
            ▼
    agx-orin:8002 (Raphael-RAG Sidecar)
            │
            ├─ Chunks text (overlapping passages)
            ├─ Embeds via BAAI/bge-small-en-v1.5 (384-dim)
            ├─ Upserts vectors → localhost:6333 (Qdrant)
            │
            ▼
    agx-orin:6333 (Qdrant Docker Container)
            │
            └─ Persists to /opt/raphael-rag/qdrant_storage
```

### Search Flow (Inference Time)

When Raphael needs context during a conversation:

1. The harness calls `rag_search` with the user's query.
2. `sync_rag.py` (or the harness directly) POSTs to `http://192.168.1.128:8002/search`.
3. The sidecar embeds the query with the BGE prefix, queries Qdrant for top

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:51 PM EST.*
