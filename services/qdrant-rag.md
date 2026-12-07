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

**Embedding model:** `BAAI/bge-small-en-v1.5` via the `fastembed` library. This produces 384-dimensional vectors. Query embeddings are prefixed with `"Represent this sentence for searching relevant passages: "` — a requirement of the BGE model family for asymmetric retrieval.

**Chunking strategy:** Documents are split into ~900-character chunks with 150-character overlap (`chunk_text(text, size=900, overlap=150)`). This ensures context isn't lost at chunk boundaries.

**Deduplication on search:** The `/search` endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by content hash (SHA-256, first 16 hex chars). This prevents near-identical chunks from crowding out diverse results.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is invoked by Raphael as a tool. It:

1. Walks both `homelab-iac` and `lab-runner` repos recursively
2. Filters to `.md`, `.yaml`, `.yml`, `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`)
3. Computes a SHA-256 hash per file and compares against `~/.cache/raphael_rag_hashes.json`
4. Sends only **changed files** to the `/index` endpoint in batches of 15
5. Updates the local hash cache on success

This incremental approach means a full sync after a small edit only re-indexes the files that actually changed.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Ansible (ai-master)                                            │
│                                                                 │
│  deploy-orin-rag.yml ──► Orin Nano                             │
│    1. mkdir /opt/raphael-rag/{qdrant_storage,cache}            │
│    2. docker run raphael-qdrant (:6333)                        │
│    3. python3 -m venv /opt/raphael-rag/venv                    │
│    4. pip install fastapi uvicorn qdrant-client fastembed      │
│    5. copy server.py → /opt/raphael-rag/server.py              │
│                                                                 │
│  deploy_rag.yml ──► Orin Nano (incremental)                    │
│    1. copy files/raphael-rag/server.py → /opt/raphael-rag/     │
│    2. handler: systemctl restart raphael-rag.service            │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow at Runtime

```
ai-master                              Orin Nano (192.168.1.116)
─────────                              ──────────────────────────
sync_rag.py                            raphael-rag.service (:8002)
  │                                      │
  │ POST /index                         │
  │ {docs: [...], reset: false}  ──────►│ chunk_text() → embed() → upsert
  │                                      │         │
  │                                      │         ▼
  │                                      │   Qdrant (:6333)
  │                                      │   collection: homelab_knowledge
  │                                      │   384-dim, cosine distance
  │                                      │
  │ POST /search                        │
  │ {query: "...", limit: 5}  ────────►│ embed(query) → query_points()
  │◄────────────────────────────────────│ deduplicate → return ranked chunks
  │                                      │
  │ {results: [{score, source,          │
  │   path, text}, ...]}                │
```

### Key Configuration Values

| Setting | Value | Source |
|---------|-------|--------|
| `RAG_URL` | `http://192.168.1.116:8002` | `config.py` |
| `ORIN_NANO_HOST` | `192.168.1.116` | `config.py` / `.env` |
| Collection name | `homelab_knowledge` | `server.py` |
| Embedding model | `BAAI/bge-small-en-v1.5` | `server.py` |
| Vector dimensions | 384 | `VectorParams(size=384)` |
| Distance metric | Cosine | `Distance.COSINE` |
| Chunk size / overlap | 900 / 150 chars | `chunk_text()` |
| Batch size (sync) | 15 docs per request | `sync_rag.py` |
| Allowed extensions | `.md`, `.yaml`, `.yml`, `.py` | `sync_rag.py` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` | `sync_rag.py` |

### Systemd & Process Management

- **Qdrant** is managed by Docker's `--restart unless-stopped` policy — it auto-starts on boot and restarts on crash.
- **Raphael-RAG** runs as `raphael-rag.service` under systemd. The `deploy_rag.yml` playbook restarts it via handler after updating `server.py`.
- Both services run as user `maynard` on the Orin Nano.

### Why This Architecture Works

The separation of concerns is deliberate: Qdrant handles the heavy lifting of vector storage and ANN (approximate nearest neighbor) search, while the FastAPI sidecar handles the domain-specific logic (chunking, embedding, deduplication, query prefixing). The sync client on ai-master keeps the index fresh without requiring the Orin Nano to have direct access to the Git repos — it just receives HTTP POSTs with document payloads. The hash-based incremental sync means routine operations only touch a handful of files, keeping latency low even as the knowledge base grows.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:33 PM EST.*
