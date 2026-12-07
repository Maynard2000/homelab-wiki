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
| `/search` | POST | Embeds a natural-language query, searches Qdrant, deduplicates results, and returns ranked chunks |

The sidecar uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model to produce 384-dimensional embeddings locally on the Orin Nano's CPU/GPU. No external embedding API is called. The model weights are cached at `/opt/raphael-rag/cache` so they download only once.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects every `.md`, `.yaml`, `.yml`, and `.py` file (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents. This makes incremental syncs fast—typically only a handful of files change between runs.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **`deploy-orin-rag.yml`** (or `migrate-tier0-to-orin-nano.yml`) runs against the Orin Nano host with `become: true`:
   - Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, and `/opt/raphael-rag/cache/` owned by `maynard`.
   - Launches the `raphael-qdrant` Docker container (idempotent—checks if container already exists).
   - Creates a Python venv at `/opt/raphael-rag/venv`.
   - Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
   - Writes `server.py` to `/opt/raphael-rag/server.py`.

2. **`deploy_rag.yml`** handles incremental updates: copies a new `server.py` from the repo's `files/raphael-rag/` directory and triggers a handler that restarts `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master                          Orin Nano (192.168.1.116)
┌──────────────┐    POST /index    ┌─────────────────────────┐
│ sync_rag.py  │ ───────────────► │ server.py (port 8002)   │
│ (batches of  │   JSON payload   │                         │
│  15 docs)    │   {docs:[...],   │ 1. chunk_text(900 chars,│
│              │    reset: bool}  │    150 overlap)         │
└──────────────┘                  │ 2. FastEmbed → 384-dim  │
                                  │    vectors              │
                                  │ 3. qdrant upsert ───────┼──► Qdrant (port 6333)
                                  └─────────────────────────┘    collection: homelab_knowledge
                                                                 distance: COSINE
```

The `chunk_text` function splits documents into **900-character chunks with 150-character overlap**, ensuring context isn't lost at chunk boundaries. Each chunk is embedded and stored as a `PointStruct` with payload fields: `source` (repo name), `path` (relative file path), `text` (chunk content), and `hash` (for deduplication).

### Data Flow: Search

```
Raphael (LLM)                     Orin Nano
┌──────────────┐   POST /search   ┌─────────────────────────┐
│ tool call    │ ───────────────► │ server.py (port 8002)   │
│ {query,      │                  │                         │
│  limit}      │                  │ 1. Prepend BGE query    │
│              │                  │    prefix to query      │
│              │                  │ 2. Embed → 384-dim vec  │
│              │                  │ 3. qdrant.query_points ─┼──► Qdrant (port 6333)
│              │                  │    (limit * 2, cosine)  │    returns top hits
│              │                  │ 4. Deduplicate by hash  │
│              │  ◄───────────────│ 5. Return top N results │
└──────────────┘   JSON results   └─────────────────────────┘
```

The search endpoint requests **2× the requested limit** from Qdrant, then deduplicates by content hash (first 16 chars of SHA-256) to avoid returning near-identical chunks from overlapping windows. Results include `score`, `source`, `path`, and `text`.

### Configuration Reference

The `config.py` on ai-master exposes the RAG endpoint:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_NANO_HOST}:8002")
```

This is how Raphael's tool system knows where to send search queries. The sync client uses the same host but targets the `/index` endpoint directly.

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Cosine distance | Works well with normalized BGE embeddings; standard for semantic search |
| 384 dimensions | `bge-small-en-v1.5` output size—small enough for fast CPU inference on Orin Nano |
| BGE query prefix | `"Represent this sentence for searching relevant passages: "` improves retrieval quality per BGE model card |
| 900-char chunks / 150 overlap | Balances context retention vs. embedding granularity |
| Batch size 15 | Keeps individual HTTP requests small enough for the 30-second timeout |
| Hash-based dedup | Prevents duplicate chunks from accumulating when files are re-indexed without a full reset |
| Docker for Qdrant, systemd for sidecar | Qdrant is a stateless-off-the-shelf binary best containerized; the sidecar is custom code needing systemd lifecycle management |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:07 AM EST.*
