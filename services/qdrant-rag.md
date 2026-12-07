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
| `/search` | POST | Embeds a natural-language query and returns deduplicated, ranked results |

**Embedding model:** `BAAI/bge-small-en-v1.5` via the `fastembed` library. This produces 384-dimensional vectors. Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with BGE's asymmetric retrieval design.

**Chunking strategy:** Documents are split into ~900-character chunks with 150-character overlap, ensuring context continuity across boundaries.

**Deduplication:** The `/search` endpoint fetches `limit * 2` raw hits, then deduplicates by SHA-256 hash of each chunk's text (first 16 hex chars). This prevents near-identical chunks from crowding results.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to keep the index fresh. It:

1. Walks `~/homelab-iac` and `~/lab-runner` recursively
2. Filters to `.md`, `.yaml`, `.yml`, `.py` files, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`
3. Computes a SHA-256 hash of each file's content
4. Compares against the previous hash cache at `~/.cache/raphael_rag_hashes.json`
5. Sends only **changed** files to `http://192.168.1.116:8002/index` in batches of 15 documents
6. Updates the hash cache on success

This incremental approach means a full sync after a small commit only re-indexes the handful of files that actually changed.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Ansible: deploy-orin-rag.yml / migrate-tier0-to-orin-nano.yml │
├─────────────────────────────────────────────────────────────────┤
│ 1. mkdir /opt/raphael-rag/{qdrant_storage,cache}               │
│ 2. docker run raphael-qdrant (port 6333, persistent volume)     │
│ 3. python3 -m venv /opt/raphael-rag/venv                       │
│ 4. pip install fastapi uvicorn[standard] qdrant-client fastembed│
│ 5. Write server.py → /opt/raphael-rag/server.py                │
│ 6. (systemd unit starts Uvicorn on port 8002)                  │
└─────────────────────────────────────────────────────────────────┘
```

For incremental updates, `deploy_rag.yml` simply copies the new `server.py` from the repo's `files/raphael-rag/` directory and fires a handler to restart `raphael-rag.service`.

### Data Flow Diagram

```
ai-master                              Orin Nano (192.168.1.116)
─────────                              ──────────────────────────
sync_rag.py                            raphael-rag.service (:8002)
  │                                      │
  │ POST /index                         │
  │ {docs: [...], reset: false}  ──────►│ chunk_text() → embed() → qdrant upsert
  │                                      │         │
  │                                      │         ▼
  │                                      │   Qdrant (:6333)
  │                                      │   collection: homelab_knowledge
  │                                      │   384-dim, cosine distance
  │                                      │
  │ POST /search                        │
  │ {query: "...", limit: 5}  ─────────►│ embed(query) → qdrant.query_points()
  │                                      │ deduplicate by hash → return top-N
  │◄────────────────────────────────────│
  │ {results: [{score, source, path, text}]}
```

### Port Map

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| Qdrant | `6333` | HTTP/REST | Internal (localhost only from sidecar) |
| Raphael-RAG API | `8002` | HTTP/REST | Network-accessible for sync & search |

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
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` |
| RAG URL (config.py) | `http://192.168.1.116:8002` | `config.py` env default |

### Systemd & Process Management

- **Qdrant** is managed by Docker's `--restart unless-stopped` policy — it auto-starts on boot and restarts on crash.
- **Raphael-RAG** runs as `raphael-rag.service` under systemd, launched via Uvicorn from the isolated venv. The `deploy_rag.yml` playbook's handler restarts this unit after code changes.

---

## Summary

The RAG stack is a clean two-service architecture: Qdrant handles vector storage and similarity search; the FastAPI sidecar handles the document lifecycle (chunking, embedding, indexing, deduplication). The sync client on ai-master keeps the index current with minimal network overhead by only shipping changed files. Everything is provisioned declaratively via Ansible and persists across reboots through Docker restart policies and systemd.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:46 AM EST.*
