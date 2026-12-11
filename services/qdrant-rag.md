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

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` to `/qdrant/storage` inside the container, so vectors survive restarts and container rebuilds.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI application served by Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of documents (with optional `deleted` list and `reset` flag), chunks them, embeds each chunk via FastEmbed, and upserts the resulting vectors into Qdrant.
- **`POST /search`** — Accepts a query string, embeds it, performs a cosine-similarity search against Qdrant, and returns the top-k matching chunks with source metadata.

The embedding model is **`BAAI/bge-small-en-v1.5`**, a lightweight 384-dimension sentence-transformer. FastEmbed runs it locally with ONNX Runtime, caching the model in `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for asymmetric retrieval quality.

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` that orchestrates the indexing pipeline:

1. **Collects** documents from three sources: `homelab-iac` (local), `lab-runner` (local), and **OtterWiki** (fetched via SSH from `WIKI_HOST`).
2. **Filters** to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories.
3. **Redacts** secrets via `redact_text()` before indexing.
4. **Hashes** each document's text (SHA-256, first 16 hex chars) and compares against the previous run's cache to identify only changed or new files.
5. **Detects deletions** by diffing old vs. new hash keys, sending deleted document paths to the sidecar.
6. **POSTs** the payload to `{RAG_URL}/index` on `agx-orin:8002`.

Recent commits added OtterWiki inclusion, deleted-document propagation, and inline `rag_search` when verified lessons match.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `agx-orin`) performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (root, `qdrant_storage`, `cache`).
2. Runs the Qdrant Docker container (`qdrant/qdrant:latest`) with port mapping `6333:6333` and volume mount for persistence.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` with the full RAG sidecar code.

### Data Flow

```
ai-master (sync_rag.py)
  │  collects .md/.yaml/.py from homelab-iac, lab-runner, OtterWiki
  │  SHA-256 diff → only changed/new docs + deleted paths
  │
  ▼  POST /index  (HTTP)
agx-orin:8002 (Raphael-RAG sidecar)
  │  chunks text → embeds via FastEmbed (bge-small-en-v1.5, 384-dim)
  │
  ▼  upsert vectors
agx-orin:6333 (Qdrant Docker container)
  │  stores vectors in "homelab_knowledge" collection
  │
  ▲  cosine similarity search
agx-orin:8002 (Raphael-RAG sidecar)
  │  returns top-k chunks with source/path metadata
  │
  ▼  POST /search  (HTTP)
ai-master (Raphael agent)
  └── injects retrieved chunks into LLM prompt context
```

### Key Configuration

- `RAG_URL` in `config.py`: `http://192.168.1.128:8002`
- `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`) — OtterWiki markdown is fetched via SSH from `/opt/otterwiki/app-data/repository`.
- The sidecar connects to Qdrant at `http://localhost:6333` (same host, no network hop).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs from Qdrant, inject into LLM prompt for grounded answers |
| **API** | Application Programming Interface | The sidecar exposes REST endpoints (`/index`, `/search`) for the sync client and agent |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint document content for incremental sync (skip unchanged files) |
| **ONNX** | Open Neural Network Exchange | FastEmbed uses ONNX Runtime to run the embedding model efficiently without PyTorch |
| **KV-cache** | Key-Value Cache | Not used in RAG itself, but the retrieved chunks help reduce redundant L

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:49 AM EST.*
