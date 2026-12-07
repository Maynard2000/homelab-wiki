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
| `/search` | POST | Embeds a natural-language query, retrieves top-K similar chunks, deduplicates by content hash |

The sidecar uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library to produce 384-dimensional embeddings. For search queries, it prepends the BGE-specific prefix `"Represent this sentence for searching relevant passages: "` to improve retrieval quality.

Documents are chunked into **900-character windows with 150-character overlap** to preserve context across boundaries. Each chunk is stored in Qdrant with metadata: `source` (repo name), `path` (relative file path), `text` (chunk content), and a SHA-256 content hash for deduplication.

### Sync Client (`sync_rag.py`)

This Python tool runs on **ai-master** and is invoked by Raphael as a tool. It walks both `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents. This makes incremental syncs fast—typically only a handful of files change between runs.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **`deploy-orin-rag.yml`** (full deploy): Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, `/opt/raphael-rag/cache/`. Launches the Qdrant Docker container. Creates a Python venv at `/opt/raphael-rag/venv`. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`. Writes `server.py` inline.

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated deploy): Same RAG tasks plus STT/TTS sidecars in a single playbook targeting `orin-nano`.

3. **`deploy_rag.yml`** (incremental update): Copies the canonical `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py` and restarts `raphael-rag.service` via a systemd handler.

### Data Flow Diagram

```
ai-master                          Orin Nano (192.168.1.116)
┌─────────────────┐               ┌──────────────────────────────────┐
│  sync_rag.py    │──POST /index──▶  Raphael-RAG (port 8002)        │
│  (hash-diff)    │               │  • chunks text (900/150 overlap) │
│                 │               │  • embeds via bge-small-en-v1.5  │
│  homelab-iac/   │               │  • upserts to Qdrant             │
│  lab-runner/    │               └──────────────┬───────────────────┘
└─────────────────┘                              │ localhost:6333
                                                ▼
                                     ┌─────────────────────┐
                                     │  Qdrant (Docker)     │
                                     │  collection:          │
                                     │  "homelab_knowledge"  │
                                     │  384-dim, cosine      │
                                     └─────────────────────┘
```

### Port & Service Map

| Service | Port | Protocol | Bound To |
|---------|------|----------|----------|
| Qdrant | `6333` | HTTP (REST) | `localhost` (container-internal) |
| Raphael-RAG | `8002` | HTTP (FastAPI/Uvicorn) | `0.0.0.0` (reachable from ai-master) |

The `config.py` on ai-master exposes `RAG_URL = "http://192.168.1.116:8002"` which Raphael uses for search queries. The sync tool posts to `http://192.168.1.116:8002/index`.

### Key Implementation Details

- **Collection name**: `homelab_knowledge`
- **Embedding model**: `BAAI/bge-small-en-v1.5` (384 dimensions)
- **Distance metric**: Cosine
- **Chunk size**: 900 characters, 150-character overlap
- **Batch size for sync**: 15 documents per HTTP POST
- **Deduplication**: SHA-256 hash (first 16 chars) of chunk text; search over-fetches at `limit * 2` then deduplicates before returning
- **Query prefix**: `"Represent this sentence for searching relevant passages: "` (BGE best practice)
- **Model cache**: `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var)
- **File ownership**: All files owned by `maynard:maynard`
- **Reset capability**: The `/index` endpoint accepts `"reset": true` to wipe and rebuild the collection from scratch

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:54 AM EST.*
