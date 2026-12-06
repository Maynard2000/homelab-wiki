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

This is a FastAPI application served by Uvicorn on port `8002`. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns Qdrant connectivity status and collection info |
| `/index` | POST | Accepts a batch of documents, chunks them, embeds them, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, retrieves top-K similar chunks, deduplicates by content hash |

The sidecar uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5` to produce 384-dimensional embeddings. For search queries, it prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) to improve retrieval quality. The Qdrant collection is named `homelab_knowledge` and is auto-created on first boot if it doesn't exist.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), and computes a SHA-256 hash of each file's content. It compares against a local hash cache at `~/.cache/raphael_rag_hashes.json` to identify changed files. Only changed (or all, on `--reset`) files are sent to the RAG sidecar in batches of 15 documents via `POST /index`.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning):
   - Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, `/opt/raphael-rag/cache/`
   - Launches the Qdrant Docker container (idempotent — checks if container exists)
   - Creates a Python venv at `/opt/raphael-rag/venv`
   - Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`
   - Writes `server.py` to `/opt/raphael-rag/server.py`

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated Tier-0 deploy):
   - Same RAG tasks as above, bundled with STT and TTS sidecars in a single playbook targeting `orin-nano`

3. **`deploy_rag.yml`** (incremental update):
   - Copies updated `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py`
   - Restarts `raphael-rag.service` via systemd handler

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│  ai-master (192.168.1.x)                                        │
│                                                                 │
│  sync_rag.py ──► walks homelab-iac/ + lab-runner/              │
│       │              collects .md/.yaml/.yml/.py files          │
│       │              diffs against hash cache                   │
│       │                                                         │
│       └──► POST http://192.168.1.116:8002/index                │
│            {"docs": [...], "reset": false}                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Orin Nano (192.168.1.116)                                      │
│                                                                 │
│  ┌──────────────────────────────────────┐                       │
│  │  raphael-rag.service (port 8002)    │                       │
│  │                                      │                       │
│  │  /index: chunk_text(900, overlap=150)                      │
│  │       → FastEmbed BAAI/bge-small-en-v1.5                  │
│  │       → 384-dim vectors per chunk   │                       │
│  │       → upsert to Qdrant            │                       │
│  │                                      │                       │
│  │  /search: embed query (with BGE prefix)                   │
│  │       → query Qdrant (limit×2, cosine)                    │
│  │       → deduplicate by content hash  │                       │
│  │       → return top-K results         │                       │
│  └──────────────┬───────────────────────┘                       │
│                 │ localhost:6333                                 │
│                 ▼                                               │
│  ┌──────────────────────────────────────┐                       │
│  │  raphael-qdrant (Docker, port 6333) │                       │
│  │  Collection: homelab_knowledge       │                       │
│  │  Vector size: 384, Distance: Cosine │                       │
│  │  Storage: /opt/raphael-rag/          │                       │
│  │           qdrant_storage/            │                       │
│  └──────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

### Key Configuration Details

| Setting | Value |
|---------|-------|
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |
| Chunk size | 900 characters |
| Chunk overlap | 150 characters |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |
| Batch size (sync) | 15 documents per request |
| Dedup strategy | SHA-256 hash of chunk text (first 16 chars) |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Hash cache location | `~/.cache/raphael_rag_hashes.json` |
| RAG URL (from config.py) | `http://192.168.1.116:8002` |

### Port Map

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| Qdrant | `6333` | HTTP | Internal (localhost from sidecar) |
| Raphael-RAG API | `8002` | HTTP | Network (ai-master calls it) |

The Qdrant port is exposed on the host for debugging but the sidecar connects via `localhost:6333`. The RAG API on `8002` is the network-facing endpoint that `sync_rag.py` and Raphael's tool system use for both indexing and search.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:27 UTC.*
