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

This is a FastAPI application that acts as the brain between raw text and Qdrant. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns Qdrant connectivity status and collection info |
| `/index` | POST | Accepts a batch of documents, chunks them, embeds them, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query and returns deduplicated, scored results |

The sidecar uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model to produce 384-dimensional embeddings locally on the Orin Nano's CPU/GPU. No external embedding API is needed.

### Sync Client (`sync_rag.py`)

This is a Python tool that runs on **ai-master** (the primary workstation). It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files, computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents via `POST /index`. This makes re-indexing fast—unchanged files are skipped entirely.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning):
   - Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, `/opt/raphael-rag/cache/`
   - Launches the Qdrant Docker container (idempotent—checks if container exists first)
   - Creates a Python venv at `/opt/raphael-rag/venv`
   - Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`
   - Writes `server.py` to `/opt/raphael-rag/server.py`

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated deployment):
   - Same RAG tasks as above, bundled with STT and TTS sidecars in a single playbook targeting `orin-nano`

3. **`deploy_rag.yml`** (incremental update):
   - Copies the latest `server.py` from `homelab-iac/files/raphael-rag/server.py`
   - Restarts `raphael-rag.service` via systemd handler

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  ai-master (192.168.1.x)                                        │
│                                                                 │
│  sync_rag.py ─── walks homelab-iac/ + lab-runner/ ──────────┐  │
│       │                                                       │  │
│       │  POST /index (batches of 15 docs)                    │  │
│       ▼                                                       │  │
└───────┼───────────────────────────────────────────────────────┘  │
        │                                                          │
        ▼                                                          │
┌─────────────────────────────────────────────────────────────────┐
│  Orin Nano (192.168.1.116)                                      │
│                                                                 │
│  ┌─────────────────────────────────────┐                        │
│  │  raphael-rag.service (port 8002)   │                        │
│  │  server.py (FastAPI + Uvicorn)     │                        │
│  │                                     │                        │
│  │  • chunk_text() → 900-char chunks  │                        │
│  │    with 150-char overlap           │                        │
│  │  • FastEmbed (bge-small-en-v1.5)   │                        │
│  │    → 384-dim vectors               │                        │
│  │  • POST /index → upsert to Qdrant  │                        │
│  │  • POST /search → query + dedup    │                        │
│  └──────────────┬──────────────────────┘                        │
│                 │ localhost:6333                                 │
│                 ▼                                               │
│  ┌─────────────────────────────────────┐                        │
│  │  raphael-qdrant (Docker, port 6333)│                        │
│  │  Collection: homelab_knowledge     │                        │
│  │  Distance: Cosine                  │                        │
│  │  Storage: /opt/raphael-rag/        │                        │
│  │           qdrant_storage/          │                        │
│  └─────────────────────────────────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

### Key Configuration Details

| Setting | Value | Source |
|---------|-------|--------|
| Collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimensions | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Chunk size | 900 characters | `chunk_text(text, size=900)` |
| Chunk overlap | 150 characters | `chunk_text(..., overlap=150)` |
| Query prefix | `"Represent this sentence for searching relevant passages: "` | `BGE_QUERY_PREFIX` |
| Dedup strategy | SHA-256 hash of chunk text (first 16 chars) | `/search` endpoint |
| Search over-fetch | `limit * 2` raw hits before dedup | `/search` endpoint |
| RAG URL (from config.py) | `http://192.168.1.116:8002` | `RAG_URL` env var |

### Search Pipeline (Step by Step)

1. A query string arrives at `POST /search` with a `limit` (default 5).
2. The query is prefixed with the BGE search instruction and embedded via FastEmbed.
3. Qdrant returns the top `limit * 2` nearest points (over-fetching to account for duplicates).
4. Each result's text is hashed (SHA-256, first 16 chars). If the hash was already seen, the result is skipped.
5. Deduplicated results are returned with `score`, `source`, `path`, and `text` fields, capped at `limit`.

### Indexing Pipeline (Step by Step)

1. `sync_rag.py` on ai-master collects files, hashes them, and identifies changed docs.
2. Changed docs are sent in batches of 15 to `POST /index`.
3. `server.py` chunks each document's text into 900-character segments with 150-character overlap.
4. Each chunk is embedded via FastEmbed into a 384-dim vector.
5. Vectors are upserted into Qdrant with payload metadata (`source`, `path`, `text`, `hash`).
6. If `reset: true` is passed (first batch of a full rebuild), the collection is cleared before upserting.

---

## Summary

The RAG stack is a self-contained semantic search system: Qdrant stores vectors, the FastAPI sidecar handles all the intelligence (chunking, embedding, deduplication), and the sync client on ai-master keeps the index fresh with minimal network overhead. Everything runs on the Orin Nano's local NVMe with no external API dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:21 AM EST.*
