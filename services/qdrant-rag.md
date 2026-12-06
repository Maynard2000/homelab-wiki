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
| `/health` | GET | Returns Qdrant connectivity status and collection info |
| `/index` | POST | Accepts a batch of documents, chunks them, generates embeddings via FastEmbed, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, retrieves top-K similar chunks from Qdrant, deduplicates by content hash, and returns scored results |

The sidecar uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library to produce 384-dimensional embeddings. For search queries, it prepends the BGE-specific prefix `"Represent this sentence for searching relevant passages: "` to improve retrieval quality. Text is chunked at **900 characters** with **150 characters of overlap** to preserve context across boundaries.

### Sync Client (`sync_rag.py`)

This Python tool runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash for each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents via `POST /index`. This makes re-indexing fast and incremental.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning): Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/`. Launches the Qdrant Docker container. Creates a Python venv at `/opt/raphael-rag/venv`. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed`. Writes `server.py` to `/opt/raphael-rag/server.py`.

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated deployment): Combines RAG provisioning with STT and TTS sidecars in a single playbook targeting `orin-nano`. Uses the same directory structure, Docker container, and venv setup.

3. **`deploy_rag.yml`** (incremental update): Copies a new `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py` and restarts `raphael-rag.service` via a systemd handler.

### Data Flow

```
ai-master                          Orin Nano (192.168.1.116)
┌─────────────────┐               ┌──────────────────────────────────┐
│  sync_rag.py    │──POST /index──▶  Raphael-RAG (port 8002)        │
│  (hash-diff)    │               │  ├─ chunk_text(900/150)          │
│                 │               │  ├─ FastEmbed (bge-small-en-v1.5)│
│                 │               │  └─ upsert vectors ──────────────▶│ Qdrant (port 6333)
│                 │               │                                  │  └─ /opt/raphael-rag/
│  Raphael tool   │──POST /search─▶  ├─ embed query + prefix         │     qdrant_storage/
│  invocation     │◀─JSON results──│  └─ query_points + dedup        │
└─────────────────┘               └──────────────────────────────────┘
```

### Key Configuration Values

| Setting | Value | Source |
|---------|-------|--------|
| Collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimensions | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Chunk size | 900 chars | `chunk_text()` default |
| Chunk overlap | 150 chars | `chunk_text()` default |
| Batch size (sync) | 15 docs | `sync_rag.py` |
| RAG URL (config.py) | `http://192.168.1.116:8002` | `RAG_URL` env var |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` | `sync_rag.py` |

### Deduplication Logic

The `/search` endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by computing a content hash (either the stored `hash` field or a fresh SHA-256 of the text truncated to 16 characters). This prevents near-duplicate chunks from crowding results, ensuring the final response contains at most `limit` unique passages ranked by cosine similarity score.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:23 UTC.*
