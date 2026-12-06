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

This is a FastAPI application that acts as the brain of the RAG pipeline. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns Qdrant connectivity status and collection info |
| `/index` | POST | Accepts a batch of documents, chunks them, embeds them, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, retrieves top-K similar chunks, deduplicates by content hash |

The sidecar uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model to generate 384-dimensional embeddings locally on the Orin Nano's CPU/GPU. No external API calls are needed for embedding generation.

### Sync Client (`sync_rag.py`)

This is a Python tool that runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), and computes a SHA-256 hash of each file's content. It then compares these hashes against a local cache (`~/.cache/raphael_rag_hashes.json`) to identify only changed files. Changed documents are sent in batches of 15 to the `/index` endpoint on the Orin Nano. This incremental approach means a typical sync only re-indexes a handful of files rather than the entire corpus.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning):
   - Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/` owned by `maynard`.
   - Launches the Qdrant Docker container (idempotent — checks if container exists first).
   - Creates a Python venv at `/opt/raphael-rag/venv`.
   - Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed` into the venv.
   - Writes `server.py` to `/opt/raphael-rag/server.py`.

2. **`deploy_rag.yml`** (incremental update):
   - Copies the latest `server.py` from `homelab-iac/files/raphael-rag/server.py` to `/opt/raphael-rag/server.py`.
   - Restarts `raphael-rag.service` via a systemd handler.

3. **`migrate-tier0-to-orin-nano.yml`** (combined Tier-0 deployment):
   - Provisions the RAG stack alongside STT and TTS sidecars in a single playbook run.

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  ai-master (192.168.1.x)                                        │
│                                                                 │
│  sync_rag.py                                                    │
│    ├── Walks ~/homelab-iac and ~/lab-runner                    │
│    ├── Filters: .md, .yaml, .yml, .py                          │
│    ├── Computes SHA-256 hash per file                          │
│    ├── Compares against ~/.cache/raphael_rag_hashes.json        │
│    └── POSTs changed docs in batches of 15 ─────────────────────┼──► Orin Nano :8002/index
└─────────────────────────────────────────────────────────────────┘                                                                   │
                                                                                                                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│  Orin Nano (192.168.1.116)                                      │
│                                                                 │
│  server.py (FastAPI, port 8002)                                 │
│    ├── /index: chunk_text(900 chars, 150 overlap)              │
│    │            → embed with BAAI/bge-small-en-v1.5 (384-dim) │
│    │            → upsert PointStruct into Qdrant               │
│    └── /search: embed query with BGE_QUERY_PREFIX              │
│                 → qdrant.query_points(limit*2)                  │
│                 → deduplicate by content hash                   │
│                 → return top-K results                          │
│                          │                                      │
│                          ▼                                      │
│  Qdrant (Docker, port 6333)                                    │
│    Collection: "homelab_knowledge"                              │
│    Vector config: size=384, distance=COSINE                     │
│    Storage: /opt/raphael-rag/qdrant_storage (NVMe)             │
└─────────────────────────────────────────────────────────────────┘
```

### Key Configuration Details

| Setting | Value | Source |
|---------|-------|--------|
| RAG URL (from ai-master) | `http://192.168.1.116:8002` | `config.py` → `RAG_URL` |
| Qdrant URL (from sidecar) | `http://localhost:6333` | `server.py` |
| Collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimensions | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Chunk size | 900 characters | `chunk_text(text, size=900)` |
| Chunk overlap | 150 characters | `chunk_text(..., overlap=150)` |
| Query prefix | `"Represent this sentence for searching relevant passages: "` | `BGE_QUERY_PREFIX` |
| Batch size (sync) | 15 documents per POST | `sync_rag.py` |
| Dedup strategy | SHA-256 hash of chunk text (first 16 chars) | `server.py` `/search` handler |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` → `ALLOWED_EXTS` |
| Skip directories | `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` | `sync_rag.py` → `SKIP_PARTS` |

### Systemd & Process Management

- **Qdrant**: Managed by Docker's `--restart unless-stopped` policy. Survives reboots automatically.
- **Raphael-RAG sidecar**: Runs as `raphael-rag.service` under systemd. The `deploy_rag.yml` playbook restarts it after updating `server.py`.
- **Docker itself**: Enabled and started via `setup-agx-orin.yml` baseline configuration.

### Search Deduplication Logic

The `/search` endpoint requests `limit * 2` raw hits from Qdrant, then deduplicates by computing a content hash of each chunk's text. This prevents near-duplicate chunks (from overlapping windows or repeated content across files) from crowding the results. Only unique chunks are returned, up to the requested limit.

---

## Summary

The RAG stack is a self-contained semantic search system: `sync_rag.py` on ai-master detects file changes and pushes them to the Orin Nano's FastAPI sidecar, which chunks, embeds, and stores vectors in Qdrant. At query time, the same sidecar embeds the user's question and retrieves the most relevant chunks — giving Raphael grounded, up-to-date knowledge about every file in the homelab's infrastructure-as-code and automation repositories.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:24 UTC.*
