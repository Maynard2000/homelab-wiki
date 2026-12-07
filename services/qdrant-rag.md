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
| `/search` | POST | Embeds a natural-language query, retrieves top-K similar chunks, deduplicates results |

The sidecar uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library to generate 384-dimensional embeddings. For search queries, it prepends the BGE-specific prefix `"Represent this sentence for searching relevant passages: "` to improve retrieval quality.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to keep the index fresh. It walks both `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), computes a SHA-256 hash of each file's content, and compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only changed or new files are sent to the RAG sidecar in batches of 15 documents.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **`deploy-orin-rag.yml`** (full provisioning):
   - Creates `/opt/raphael-rag/`, `/opt/raphael-rag/qdrant_storage/`, `/opt/raphael-rag/cache/`
   - Launches the `raphael-qdrant` Docker container (idempotent — checks if container exists first)
   - Creates a Python venv at `/opt/raphael-rag/venv`
   - Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, `fastembed`
   - Writes `server.py` with full chunking, indexing, and search logic

2. **`deploy_rag.yml`** (incremental update):
   - Copies updated `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py`
   - Restarts `raphael-rag.service` via systemd handler

### Data Flow: Indexing

```
ai-master (sync_rag.py)
  │  Walks homelab-iac + lab-runner repos
  │  Computes SHA-256 per file, diffs against hash cache
  │  Sends changed docs in batches of 15
  ▼
POST http://192.168.1.116:8002/index
  │  Body: {"docs": [{"source", "path", "text"}], "reset": false}
  ▼
server.py /index endpoint
  │  Chunks each doc (900 chars, 150 overlap)
  │  Embeds chunks via fastembed (BAAI/bge-small-en-v1.5)
  │  Upserts PointStruct vectors into Qdrant collection "homelab_knowledge"
  ▼
Qdrant (localhost:6333)
  │  Stores 384-dim vectors with payload: source, path, text, hash
```

### Data Flow: Search

```
Raphael (LLM tool call)
  │  POST http://192.168.1.116:8002/search
  │  Body: {"query": "what port does qdrant run on", "limit": 5}
  ▼
server.py /search endpoint
  │  Prepends BGE query prefix
  │  Embeds query → 384-dim vector
  │  Calls qdrant.query_points(limit=10, with_payload=True)
  │  Deduplicates by content hash (handles overlapping chunks)
  │  Returns top-K results with score, source, path, text
  ▼
Raphael receives context chunks → feeds to LLM prompt
```

### Key Configuration Values

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Chunk size | 900 characters |
| Chunk overlap | 150 characters |
| Index batch size | 15 documents per request |
| Search over-fetch | `limit * 2` (then deduplicated down to `limit`) |
| Allowed file extensions | `.md`, `.yaml`, `.yml`, `.py` |
| Hash cache location | `~/.cache/raphael_rag_hashes.json` |
| RAG URL (from config.py) | `http://192.168.1.116:8002` |

### Network Topology

All RAG traffic stays on the local network. The sidecar connects to Qdrant via `localhost:6333` (same host). External access from ai-master hits port `8002` on the Orin Nano. The `config.py` on ai-master exposes `RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_NANO_HOST}:8002")` so any tool can reference it by environment variable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:14 AM EST.*
