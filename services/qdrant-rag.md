# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG (Retrieval-Augmented Generation) stack gives the LLM semantic memory over the homelab. It consists of two tightly coupled components running on the **Orin Nano** (`192.168.1.116`): a **Qdrant** vector database that stores and retrieves high-dimensional embeddings, and a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions like "what port does Qdrant run on?" by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac` and `lab-runner` repositories.

---

## What Is Installed & Configured

| Component | Host | Port | Runtime | Storage Path |
|-----------|------|------|---------|--------------|
| Qdrant Vector DB | Orin Nano | `6333` | Docker container (`raphael-qdrant`) | `/opt/raphael-rag/qdrant_storage` |
| Raphael-RAG Sidecar | Orin Nano | `8002` | systemd (`raphael-rag.service`) via Uvicorn | `/opt/raphael-rag/server.py` |
| Embedding Model Cache | Orin Nano | — | On-disk cache | `/opt/raphael-rag/cache` |
| Python venv | Orin Nano | — | Isolated virtualenv | `/opt/raphael-rag/venv` |
| Sync Client (`sync_rag.py`) | ai-master | — | Python tool (invoked by Raphael) | `~/.cache/raphael_rag_hashes.json` |

The Ansible playbook `deploy-orin-rag.yml` (and its successor `migrate-tier0-to-orin-nano.yml`) provisions everything: directories, the Docker container, the Python venv, pip dependencies (`fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`), and writes `server.py` to disk. A lighter playbook `deploy_rag.yml` handles incremental updates by copying a new `server.py` from `files/raphael-rag/` and restarting the systemd unit.

---

## Component Roles in Plain English

### Qdrant Vector Database

Qdrant is an open-source vector similarity search engine. In this homelab it stores **384-dimensional embeddings** of text chunks from every indexed file. When Raphael needs to answer a question, it sends a query embedding to Qdrant, which returns the most semantically similar chunks using **cosine distance**. Qdrant runs as a single Docker container with persistent storage on local NVMe, ensuring vectors survive reboots.

The container is launched with:

```bash
docker run -d --name raphael-qdrant --restart unless-stopped \
  -p 6333:6333 -v /opt/raphael-rag/qdrant_storage:/qdrant/storage \
  qdrant/qdrant:latest
```

### Raphael-RAG Sidecar (`server.py`)

This is a FastAPI application that acts as the bridge between raw text and Qdrant. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Liveness check — confirms Qdrant connectivity and collection status |
| `/index` | POST | Accepts a batch of documents, chunks them, generates embeddings, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, searches Qdrant, deduplicates results, and returns ranked chunks |

The sidecar uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5` to produce 384-dimensional embeddings locally on the Orin Nano. No external API calls are needed for embedding generation. The model weights are cached at `/opt/raphael-rag/cache` so they only download once.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to keep the index fresh. It walks both `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents. If nothing changed, it reports "RAG up-to-date" and exits immediately.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning): Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/`. Launches the Qdrant Docker container. Creates a Python venv at `/opt/raphael-rag/venv`. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`. Writes `server.py` inline.

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated Tier-0 deploy): Performs the same RAG provisioning alongside STT and TTS sidecars in a single playbook run against the `orin-nano` host.

3. **`deploy_rag.yml`** (incremental update): Copies the latest `server.py` from `files/raphael-rag/` in the repo to `/opt/raphael-rag/server.py`, then triggers a handler to restart `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master (sync_rag.py)
  │  walks homelab-iac/ and lab-runner/
  │  filters by extension, skips excluded dirs
  │  hashes content, diffs against ~/.cache/raphael_rag_hashes.json
  │
  ├─ POST http://192.168.1.116:8002/index
  │   body: {"docs": [{"source": "homelab-iac", "path": "...", "text": "..."}], "reset": false}
  │
  ▼
Orin Nano (server.py)
  │  chunks text at 900 chars with 150-char overlap
  │  embeds each chunk via FastEmbed (BAAI/bge-small-en-v1.5) → 384-dim vector
  │  upserts PointStruct vectors into Qdrant collection "homelab_knowledge"
  │
  ▼
Qdrant (port 6333, Docker)
  │  stores vectors + payload (source, path, text, hash)
  │  persists to /opt/raphael-rag/qdrant_storage/
```

### Data Flow: Search

```
Raphael (LLM tool call)
  │
  ├─ POST http://192.168.1.116:8002/search
  │   body: {"query": "what port does qdrant run on", "limit": 5}
  │
  ▼
Orin Nano (server.py)
  │  prepends BGE query prefix: "Represent this sentence for searching relevant passages: "
  │  embeds query → 384-dim vector
  │  queries Qdrant for top (limit × 2) points with cosine distance
  │  deduplicates by content hash (first 16 chars of SHA-256)
  │  returns top `limit` results with score, source, path, text
  │
  ▼
Response: {"results": [{"score": 0.87, "source": "homelab-iac", "path": "playbooks/deploy-orin-rag.yml", "text": "..."}]}
```

### Key Configuration Values

| Setting | Value | Source |
|---------|-------|--------|
| Qdrant collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimensions | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Chunk size | 900 characters | `chunk_text()` default |
| Chunk overlap | 150 characters | `chunk_text()` default |
| Query prefix | `"Represent this sentence for searching relevant passages: "` | `BGE_QUERY_PREFIX` |
| Batch size (sync) | 15 documents per POST | `sync_rag.py` |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` |
| RAG URL (from config.py) | `http://192.168.1.116:8002` | `RAG_URL` env var |

### Systemd & Process Management

The RAG sidecar runs under `raphael-rag.service` (referenced in `deploy_rag.yml`'s handler). The Qdrant container uses Docker's `--restart unless-stopped` policy, so it auto-starts on boot independently of systemd. The sidecar itself is started via Uvicorn from the venv at `/opt/raphael-rag/venv`, serving on port `8002`. Both services are owned by user `maynard`.

### Deduplication Logic

The `/search` endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by computing a content hash (either from a stored `hash` field in the payload, or by hashing the `text` field on the fly). This prevents near-duplicate chunks from the same file from crowding out results from other files. The first `limit` unique results are returned.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:21 UTC.*
