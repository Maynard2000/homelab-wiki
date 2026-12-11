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

The sidecar (`server.py`) is a Python FastAPI application served by Uvicorn on port `8002`. It provides two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional deletions and a `reset` flag), chunks them, generates embeddings via FastEmbed, and upserts vectors into Qdrant.
- **`POST /search`** — Accepts a query string, embeds it, performs a cosine-similarity search against Qdrant, and returns the top-k matching chunks with source metadata.

The embedding model is **`BAAI/bge-small-en-v1.5`**, a lightweight 384-dimension model cached at `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for better retrieval accuracy.

### Sync Client (`sync_rag.py`)

This tool runs on `ai-master` and orchestrates the full indexing pipeline:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` for `.md` files)
2. **Filters** by allowed extensions (`.md`, `.yaml`, `.yml`, `.py`) and skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed or new files.
5. **Detects deletions** by comparing stale keys (present in old hash cache but absent from current collection).
6. **POSTs** the delta (new/changed docs + deleted paths) to the sidecar's `/index` endpoint.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `hosts: agx-orin`) performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (including `qdrant_storage` and `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and a bind-mount for persistent storage.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow Diagram

```
ai-master (sync_rag.py)
  │
  ├─ reads ~/homelab-iac/**/*.md,*.yaml,*.py
  ├─ reads ~/lab-runner/**/*.md,*.yaml,*.py
  ├─ SSH → WIKI_HOST → reads /opt/otterwiki/app-data/repository/**/*.md
  │
  └─ POST http://192.168.1.128:8002/index
        │
        ▼
  agx-orin:8002 (Raphael-RAG sidecar)
        │
        ├─ chunks text (1000 chars, 150 overlap)
        ├─ embeds via FastEmbed (bge-small-en-v1.5, 384-dim)
        └─ upserts → localhost:6333 (Qdrant)
        
  Inference time:
  ai-master → POST http://192.168.1.128:8002/search
        │
        ▼
  agx-orin:8002 → embeds query → cosine search → returns top-k chunks
```

### Key Configuration

- `config.py` sets `RAG_URL = os.getenv("RAG_URL", "http://192.168.1.128:8002")`
- `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`) for OtterWiki document retrieval
- The sidecar connects to Qdrant via `http://localhost:6333` (same host, no network hop)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Lets the LLM ground answers in real homelab docs instead of hallucinating |
| **API** | Application Programming Interface | The HTTP contract between sync client, sidecar, and Qdrant |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to detect file changes for incremental sync (avoids re-indexing unchanged files) |
| **SSH** | Secure Shell | Protocol used to remotely read OtterWiki files from `WIKI_HOST` |
| **TLS** | Transport Layer Security | Not used internally (localhost), but relevant if exposing Qdrant externally |
| **KV-cache

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:54 PM EST.*
