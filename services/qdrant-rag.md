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
| `/search` | POST | Embeds a natural-language query and returns deduplicated, scored results |

The sidecar uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model to produce 384-dimensional embeddings locally on the Orin Nano's CPU/GPU. No external embedding API is needed. The model weights are cached at `/opt/raphael-rag/cache` so they download only once.

### Sync Client (`sync_rag.py`)

This runs on **ai-master** and is invoked by Raphael as a tool. It walks both the `homelab-iac` and `lab-runner` repositories, collects all `.md`, `.yaml`, `.yml`, and `.py` files (skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`), and computes a SHA-256 hash for each file's content. It compares against a local hash cache at `~/.cache/raphael_rag_hashes.json` to identify changed files. Only changed (or all, on `--reset`) files are sent to the RAG sidecar in batches of 15 documents via `POST http://192.168.1.116:8002/index`.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **`deploy-orin-rag.yml`** (full deploy) or **`migrate-tier0-to-orin-nano.yml`** (combined Tier-0 deploy) creates the directory tree under `/opt/raphael-rag/`, launches the Qdrant Docker container, builds the Python venv, installs pip packages, and writes `server.py` inline.

2. **`deploy_rag.yml`** (incremental update) copies a new `server.py` from `files/raphael-rag/` to `/opt/raphael-rag/server.py` and triggers a handler that restarts `raphael-rag.service` via systemd.

### Data Flow: Indexing

```
ai-master                          Orin Nano (192.168.1.116)
┌──────────────┐                   ┌─────────────────────────────────┐
│ sync_rag.py  │──POST /index────▶│  server.py (port 8002)          │
│              │  JSON batch of   │    ├── chunk_text() 900 chars    │
│ walks repos  │  {docs, reset}   │    ├── FastEmbed embed()         │
│ hashes files │                   │    └── qdrant upsert ──────────▶│ Qdrant (port 6333)
└──────────────┘                   └─────────────────────────────────┘
```

Documents are chunked at **900 characters** with **150 characters of overlap** to preserve context across boundaries. Each chunk is embedded into a 384-dim vector and upserted into the `homelab_knowledge` collection with metadata: `source` (repo name), `path` (relative file path), `text` (chunk content), and a content hash for deduplication.

### Data Flow: Search

```
Raphael LLM                       Orin Nano
┌──────────────┐                  ┌─────────────────────────────────┐
│ tool call    │──POST /search──▶│  server.py (port 8002)          │
│ "what port…" │  {query, limit} │    ├── prepend BGE query prefix  │
│              │                  │    ├── FastEmbed embed()         │
│              │◀─JSON results───│    └── qdrant.query_points() ───▶│ Qdrant cosine search
└──────────────┘                  │    deduplicate by hash           │
                                  └─────────────────────────────────┘
```

The search endpoint prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) to the user's query before embedding, then requests `limit * 2` raw hits from Qdrant. It deduplicates by content hash (first 16 hex chars of SHA-256) and returns the top `limit` results with scores, source, path, and text.

### Configuration Reference

The RAG URL is defined in `config.py` as:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_NANO_HOST}:8002")
```

This is consumed by Raphael's tool system and by `sync_rag.py` (which hardcodes the same URL pattern). The Orin Nano host defaults to `192.168.1.116`.

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| 384-dim embeddings (`bge-small-en-v1.5`) | Small model fits in Orin Nano memory; fast CPU inference |
| Cosine distance | Standard for normalized text embeddings |
| 900-char chunks, 150 overlap | Balances retrieval granularity with context preservation |
| Batch size 15 in sync client | Keeps HTTP payloads small; avoids timeout on 30s limit |
| Hash-based incremental sync | Avoids re-embedding unchanged files; fast periodic updates |
| Docker for Qdrant, systemd for sidecar | Qdrant is stateless infra; sidecar needs Python venv and custom code |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:28 AM EST.*
