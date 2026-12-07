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
| `/index` | POST | Accepts a batch of documents, chunks them, embeds them, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query and returns deduplicated, semantically ranked results |

**Embedding model:** `BAAI/bge-small-en-v1.5` via the `fastembed` library. This produces 384-dimensional vectors. The model weights are cached at `/opt/raphael-rag/cache` (controlled by `FASTEMBED_CACHE_PATH`).

**Chunking strategy:** Documents are split into ~900-character chunks with 150-character overlap, ensuring context continuity across boundaries.

**Deduplication on search:** The `/search` endpoint requests `limit * 2` raw hits from Qdrant, then deduplicates by content hash (SHA-256, first 16 hex chars). This prevents near-identical chunks from crowding results. Each result includes `score`, `source`, `path`, and `text`.

**Query prefix:** Searches prepend `"Represent this sentence for searching relevant passages: "` to the query string — a BGE-model convention that improves retrieval quality.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is invoked by Raphael as a tool. It:

1. Walks `~/homelab-iac` and `~/lab-runner` recursively
2. Filters to `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`
3. Computes a SHA-256 hash per file and compares against `~/.cache/raphael_rag_hashes.json`
4. Only sends **changed** files to the RAG sidecar in batches of 15 documents
5. Updates the hash cache on success

This incremental approach means a full re-index only happens on `--reset`; normal runs are fast and only touch modified files.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Ansible: deploy-orin-rag.yml / migrate-tier0-to-orin-nano.yml │
├─────────────────────────────────────────────────────────────────┤
│ 1. mkdir /opt/raphael-rag/{qdrant_storage,cache}               │
│ 2. docker run raphael-qdrant (port 6333, volume mount)         │
│ 3. python3 -m venv /opt/raphael-rag/venv                       │
│ 4. pip install fastapi uvicorn[standard] qdrant-client fastembed│
│ 5. copy server.py → /opt/raphael-rag/server.py                 │
│ 6. systemd unit raphael-rag.service starts Uvicorn on :8002    │
└─────────────────────────────────────────────────────────────────┘
```

The `deploy_rag.yml` playbook is the lightweight update path — it copies a new `server.py` from the repo's `files/raphael-rag/` directory and triggers a `systemctl restart raphael-rag.service` via a handler.

### Data Flow at Runtime

```
ai-master (Raphael agent)
    │
    │  sync_rag.py walks repos, diffs hashes
    │  POST http://192.168.1.116:8002/index
    │  (batches of 15 docs, JSON body)
    ▼
┌──────────────────────────────────────┐
│  Raphael-RAG Sidecar (:8002)         │
│                                      │
│  1. chunk_text(text, 900, 150)       │
│  2. embedder.embed(chunks)           │
│     → 384-dim vectors (bge-small)    │
│  3. qdrant.upsert(points)            │
└──────────────┬───────────────────────┘
               │ localhost:6333
               ▼
┌──────────────────────────────────────┐
│  Qdrant (Docker, :6333)              │
│  Collection: homelab_knowledge       │
│  Distance: Cosine, dim=384           │
│  Storage: /opt/.../qdrant_storage    │
└──────────────────────────────────────┘
```

When Raphael needs to **query** the index, it calls `POST http://192.168.1.116:8002/search` with a natural-language question and a `limit`. The sidecar embeds the query (with the BGE prefix), hits Qdrant's `query_points`, deduplicates results by content hash, and returns ranked chunks. Raphael then injects those chunks into the LLM prompt as grounding context.

### Key Configuration Values

| Setting | Value | Source |
|---------|-------|--------|
| `RAG_URL` | `http://192.168.1.116:8002` | `config.py` |
| `ORIN_NANO_HOST` | `192.168.1.116` | `config.py` / `.env` |
| Collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimension | 384 | `server.py` |
| Distance metric | Cosine | `server.py` |
| Chunk size / overlap | 900 / 150 chars | `server.py` |
| Batch size (sync) | 15 docs | `sync_rag.py` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` | `sync_rag.py` |

### Ownership & Security

All files under `/opt/raphael-rag/` are owned by user `maynard` (group `maynard`). The systemd service runs as `maynard`. Qdrant's Docker container uses `--restart unless-stopped` for resilience. No authentication is configured on either port — they are only reachable on the local LAN (`192.168.1.116`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:19 UTC.*
