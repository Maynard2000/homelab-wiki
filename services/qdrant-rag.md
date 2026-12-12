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

Qdrant is a purpose-built vector similarity search engine. Instead of matching keywords, it matches *meaning*. Each document chunk is converted into a 384-float vector by the embedding model; Qdrant then finds the vectors closest to a query vector using cosine distance.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application running on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of document items (source, path, text) plus optional deleted paths and a `reset` flag. It chunks each document, generates embeddings via **FastEmbed** using the `BAAI/bge-small-en-v1.5` model, and upserts the resulting vectors into Qdrant. Deleted paths are removed from the collection via `FilterSelector`.
- **`POST /search`** — Accepts a query string, optional `limit`, and optional filters (`source`, `status`, `project`, `target_hw`). It embeds the query (with the BGE query prefix `"Represent this sentence for searching relevant passages: "`), performs a nearest-neighbor search in Qdrant, and returns the top-k matching chunks with their source metadata.

The sidecar uses a dedicated Python virtualenv at `/opt/raphael-rag/venv` with packages: `fastapi`, `uvicorn`, `qdrant-client`, and `fastembed`. The FastEmbed model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline. It:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (local `~/homelab-iac`)
   - `lab-runner` repo (local `~/lab-runner`)
   - **OtterWiki** (remote, via SSH to `WIKI_HOST` at `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts secrets** via `redact_text()` before indexing.
4. **Computes SHA-256 hashes** per document and compares against `~/.cache/raphael_rag_hashes.json` to identify only changed or new files (incremental sync).
5. **Detects deletions** by comparing current keys against previous hashes.
6. **POSTs** the payload to `{RAG_URL}/index` on `agx-orin:8002`.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The canonical playbook is **`deploy-orin-rag.yml`**, targeting `hosts: agx-orin`. It performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (including `qdrant_storage` and `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount for persistent storage.
3. Creates a Python virtualenv and installs `fastapi`, `uvicorn`, `qdrant-client`, `fastembed`.
4. Writes `server.py` to `/opt/raphael-rag/server.py`.

### Data Flow

```
ai-master (sync_rag.py)
  │
  ├─ Reads homelab-iac, lab-runner locally
  ├─ SSHs to WIKI_HOST for OtterWiki .md files
  ├─ Redacts secrets, hashes, diffs
  │
  ▼
agx-orin:8002 (Raphael-RAG sidecar)
  │
  ├─ Chunks documents (512 tokens, 150 overlap)
  ├─ Embeds via FastEmbed (BAAI/bge-small-en-v1.5)
  ├─ Upserts vectors → Qdrant :6333
  │
  ▼
Qdrant (raphael-qdrant container, :6333)
  └─ Collection: homelab_knowledge (384-dim, cosine)
```

During inference, Raphael calls `rag_search` against `agx-orin:8002/search` to ground answers in live playbooks and wiki documentation.

### Port Summary

- **`6333`** — Qdrant REST API (internal + host-mapped)
- **`8002`** — Raphael-RAG FastAPI sidecar (index + search)

### Key Configuration

- `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`
- `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`)
- Collection name: `homelab_knowledge`
- Embedding model: `BAAI/bge-small-en-v1.5` (384 dimensions)
- Chunking: 512 tokens with 150-token overlap
- Query prefix: `"Represent this sentence for searching relevant passages: "`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:45 PM EST.*
