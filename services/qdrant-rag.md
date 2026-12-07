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
| `/search` | POST | Embeds a natural-language query and returns deduplicated, ranked results |

The sidecar uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5` to generate 384-dimensional embeddings. The model weights are cached at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists in Qdrant and creates it if not.

### Sync Client (`sync_rag.py`)

This Python script runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), and computes a SHA-256 hash for each file's content. It compares these hashes against a local cache at `~/.cache/raphael_rag_hashes.json` to identify changed files. Only changed documents are sent to the RAG sidecar in batches of 15 via `POST http://192.168.1.116:8002/index`. A `--reset` flag wipes and re-indexes everything.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning): Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/`. Launches the Qdrant Docker container. Creates a Python venv at `/opt/raphael-rag/venv`. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv. Writes `server.py` to `/opt/raphael-rag/server.py`.

2. **`migrate-tier0-to-orin-nano.yml`** (consolidated Tier-0 deploy): Performs the same RAG provisioning alongside STT and TTS sidecars. Uses the variable `qdrant_port: 6333` and `rag_api_port: 8002`.

3. **`deploy_rag.yml`** (incremental update): Copies a new `server.py` from `files/raphael-rag/` in the repo to `/opt/raphael-rag/server.py`, then triggers a handler that restarts `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master                          Orin Nano (192.168.1.116)
┌──────────────┐                   ┌─────────────────────────────────┐
│ sync_rag.py  │  POST /index     │  Raphael-RAG (port 8002)        │
│              │───batch of 15───▶│  1. chunk_text(900 chars, 150    │
│  walks       │   {docs, reset}  │     overlap}                    │
│  homelab-iac │                   │  2. FastEmbed bge-small-en-v1.5 │
│  + lab-runner│                   │     → 384-dim vectors           │
└──────────────┘                   │  3. upsert → Qdrant (port 6333) │
                                   └─────────────────────────────────┘
```

Documents are chunked at **900 characters** with **150 characters of overlap** to preserve context across boundaries. Each chunk is embedded into a 384-dimensional vector and upserted into Qdrant with metadata: `source` (repo name), `path` (relative file path), `text` (chunk content), and a `hash` for deduplication.

### Data Flow: Search

```
Raphael LLM                       Orin Nano
┌──────────────┐  POST /search   ┌──────────────────────────────────┐
│  "what port  │──{query,limit}─▶│ 1. prepend BGE query prefix      │
│   does       │                 │ 2. embed query → 384-dim vector   │
│   Qdrant     │                 │ 3. qdrant.query_points(limit*2)   │
│   run on?"   │                 │ 4. deduplicate by chunk hash      │
│              │◀─{results}──────│ 5. return top-limit scored chunks │
└──────────────┘                 └──────────────────────────────────┘
```

The search endpoint prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) to the user's query before embedding. It requests `limit * 2` raw hits from Qdrant, then deduplicates by chunk hash (first 16 hex chars of SHA-256), returning the top `limit` unique results with scores rounded to 4 decimal places.

### Network Topology

| Service | Listen Port | Accessible From |
|---------|-------------|-----------------|
| Qdrant | `6333` | `localhost` only (sidecar connects via `http://localhost:6333`) |
| Raphael-RAG API | `8002` | LAN (`http://192.168.1.116:8002`) |

The `config.py` on ai-master exposes `RAG_URL = "http://192.168.1.116:8002"` so any Raphael tool can reach the sidecar. The wiki planner's RAG query for this service is: `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`.

### Key Configuration Values

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | `384` |
| Distance metric | `Cosine` |
| Chunk size | `900` characters |
| Chunk overlap | `150` characters |
| Batch size (sync) | `15` documents per request |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Hash cache location | `~/.cache/raphael_rag_hashes.json` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:44 PM EST.*
