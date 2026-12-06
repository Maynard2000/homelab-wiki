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

The `--restart unless-stopped` flag ensures Qdrant comes back after a host reboot without manual intervention. The volume mount maps the container's internal `/qdrant/storage` to the NVMe-backed path so data persists across container recreations.

### Raphael-RAG Sidecar (`server.py`)

This is a FastAPI application that acts as the brain of the RAG pipeline. It exposes three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns Qdrant collection status and embedder model name |
| `/index` | POST | Accepts a batch of documents, chunks them, generates embeddings, and upserts into Qdrant |
| `/search` | POST | Embeds a natural-language query, searches Qdrant, deduplicates results, and returns ranked chunks |

The sidecar uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library to generate 384-dimensional embeddings. For queries, it prepends the BGE-specific prefix `"Represent this sentence for searching relevant passages: "` to improve retrieval quality — a detail that matters because BGE models are trained asymmetrically for query vs. passage encoding.

The collection is named `homelab_knowledge` and is created automatically on first startup via `ensure_collection()`.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is the tool Raphael invokes to push documentation into the index. It walks both `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), and computes a SHA-256 hash of each file's content. It compares these hashes against a local cache at `~/.cache/raphael_rag_hashes.json` to identify only changed files. Changed documents are sent in batches of 15 to the `/index` endpoint on the Orin Nano. A `reset: true` flag on the first batch clears the entire collection before re-indexing.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **`deploy-orin-rag.yml`** (or `migrate-tier0-to-orin-nano.yml`) creates the directory tree under `/opt/raphael-rag/`, launches the Qdrant Docker container, sets up a Python venv, installs pip dependencies, and writes `server.py` with the full application code inline.

2. **`deploy_rag.yml`** is the lightweight update path: it copies a new `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py` and triggers a handler that restarts `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master                          Orin Nano (192.168.1.116)
┌──────────────┐    POST /index    ┌─────────────────────────┐
│ sync_rag.py  │ ───────────────► │ raphael-rag (port 8002) │
│ (batches of  │   JSON: docs[]   │  chunk_text(900, 150)   │
│  15 files)   │                  │  fastembed → 384-dim vec │
└──────────────┘                  │  qdrant upsert ──────────┼──► Qdrant (port 6333)
                                  └─────────────────────────┘    Docker: raphael-qdrant
                                                                 Storage: /opt/raphael-rag/qdrant_storage
```

The `chunk_text` function splits documents into **900-character chunks with 150-character overlap**, ensuring context continuity across chunk boundaries. Each chunk is embedded and upserted as a `PointStruct` with payload metadata (`source`, `path`, `text`, `hash`).

### Data Flow: Search

```
Raphael (LLM tool call)           Orin Nano
┌──────────────┐   POST /search   ┌─────────────────────────┐
│ Query string │ ───────────────► │ raphael-rag (port 8002) │
│ + limit      │                  │ BGE query prefix + embed │
│              │ ◄─────────────── │ qdrant.query_points()    │
│              │  results[]       │ deduplicate by hash      │
└──────────────┘                  └─────────────────────────┘
```

The search endpoint requests `limit * 2` raw hits from Qdrant, then deduplicates by content hash (first 16 chars of SHA-256) to avoid returning near-identical chunks. It returns the top `limit` unique results with `score`, `source`, `path`, and `text` fields.

### Configuration Reference

The RAG URL is defined in `config.py` as:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_NANO_HOST}:8002")
```

This is consumed by `sync_rag.py` (which targets `http://{ORIN_NANO_HOST}:8002/index` directly) and by the Raphael toolchain when invoking semantic search. The Orin Nano host defaults to `192.168.1.116`.

### Key Design Decisions

- **Incremental sync via content hashing** avoids re-embedding unchanged files, keeping sync times low even as the repos grow.
- **Batch size of 15** balances throughput against memory pressure on the Orin Nano's unified memory architecture.
- **Deduplication at search time** (not index time) means the index can contain overlapping chunks from the same file without polluting results.
- **Local NVMe storage** for Qdrant keeps vector operations fast and avoids network-dependent latency for the most frequent operation (embedding similarity search).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:34 UTC.*
