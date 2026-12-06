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

This is a FastAPI application that acts as the brain between raw documents and Qdrant. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns Qdrant connectivity status |
| `/index` | POST | Accepts a batch of documents, chunks them, embeds them, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query and returns the top-K most similar chunks, deduplicated by content hash |

The sidecar uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5` to produce 384-dimensional embeddings. For search queries, it prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) to improve retrieval quality — a best practice for the BGE model family.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to keep the index fresh. It walks both `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning): Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/`. Launches the Qdrant Docker container. Creates a Python venv at `/opt/raphael-rag/venv`. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`. Writes `server.py` inline.

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated deploy): Same RAG tasks bundled with STT and TTS sidecars for the Orin Nano migration. Uses the same `rag_root`, `qdrant_port: 6333`, and `rag_api_port: 8002` variables.

3. **`deploy_rag.yml`** (incremental update): Copies an updated `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py` and triggers a handler that restarts `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master (sync_rag.py)
  │  Walks homelab-iac/ and lab-runner/ repos
  │  Filters: .md, .yaml, .yml, .py only
  │  Diffs against ~/.cache/raphael_rag_hashes.json
  │  Batches changed files (15 per batch)
  │
  ▼  POST http://192.168.1.116:8002/index
     {"docs": [{"source": "homelab-iac", "path": "...", "text": "..."}], "reset": false}
  │
  ▼  server.py /index endpoint
     1. chunk_text() splits each doc into ~900-char chunks with 150-char overlap
     2. FastEmbed (BAAI/bge-small-en-v1.5) embeds each chunk → 384-dim vector
     3. qdrant_client upserts PointStruct(id, vector, payload={source, path, text, hash})
  │
  ▼  Qdrant (localhost:6333)
     Collection: "homelab_knowledge"
     Distance: COSINE
     Storage: /opt/raphael-rag/qdrant_storage (NVMe-backed)
```

### Data Flow: Search

```
Raphael (LLM tool call)
  │
  ▼  POST http://192.168.1.116:8002/search
     {"query": "what port does qdrant run on", "limit": 5}
  │
  ▼  server.py /search endpoint
     1. Prepends BGE query prefix to the query string
     2. FastEmbed embeds the prefixed query → 384-dim vector
     3. qdrant.query_points(collection="homelab_knowledge", query=vec, limit=10)
     4. Deduplicates results by content hash (SHA-256 first 16 chars)
     5. Returns top-K results with score, source, path, text
  │
  ▼  Response: {"results": [{"score": 0.87, "source": "homelab-iac", "path": "...", "text": "..."}]}
```

### Key Configuration Details

| Setting | Value | Source |
|---------|-------|--------|
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` constant `MODEL_NAME` |
| Vector dimension | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Collection name | `homelab_knowledge` | `server.py` constant `COLLECTION` |
| Chunk size | 900 characters | `chunk_text()` default |
| Chunk overlap | 150 characters | `chunk_text()` default |
| Search fetch multiplier | 2× limit (for dedup headroom) | `limit=req.limit * 2` in `/search` |
| Sync batch size | 15 documents | `sync_rag.py` `batch_size = 15` |
| RAG URL (from config.py) | `http://192.168.1.116:8002` | `RAG_URL` env var / default |
| Qdrant URL (from config.py) | `http://localhost:6333` | Hardcoded in `server.py` |

### Port Map Summary

| Port | Service | Protocol | Access |
|------|---------|----------|--------|
| `6333` | Qdrant Vector DB | HTTP (REST) | Internal only (localhost from sidecar) |
| `8002` | Raphael-RAG Sidecar | HTTP (FastAPI) | Network-accessible from ai-master |

The Qdrant port is bound to the host but only consumed by the sidecar via `localhost:6333`. The RAG sidecar on port `8002` is the network-facing entry point that ai-master's `sync_rag.py` and Raphael's tool calls hit directly.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:20 UTC.*
