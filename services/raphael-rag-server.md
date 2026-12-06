# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is designed to be consumed by other Raphael components (wiki planner, lab-runner tools) that need context-aware answers from indexed knowledge bases.

---

## 1. What Is Installed & Configured

| Component | Detail |
|-----------|--------|
| **Framework** | FastAPI (Python) |
| **Embedding Model** | `BAAI/bge-small-en-v1.5` via FastEmbed |
| **Vector DB** | Qdrant (localhost, port `6333`) |
| **Collection** | `homelab_knowledge` — 384-dim vectors, cosine distance |
| **Model Cache** | `/opt/raphael-rag/cache` |
| **Deployment** | Ansible playbook: `deploy-orin-rag.yml` |
| **Node** | Orin Nano |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name, model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (source, path, text), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit, embeds the query with the BGE prefix, queries Qdrant for the nearest vectors, deduplicates results by content hash, and returns ranked passages with scores.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors. At index time, each chunk is prefixed with its source/path for context (e.g., `[homelab-iac/server.py]\n<chunk text>`). At query time, the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to improve retrieval quality — this is a requirement of the BGE model family.

### Markdown Chunking (`chunk_markdown`)

Documents are split intelligently:

- **Block-aware**: Headings and short blocks are merged with the following paragraph to preserve context.
- **Size target**: ~900 characters per chunk with 140-character overlap to avoid losing information at boundaries.
- **Oversized blocks**: Sliding-window split with the configured step size.

### Deduplication (`/search`)

Raw Qdrant results are fetched at `limit × 2`, then deduplicated by a SHA-256 hash of normalized whitespace text. This prevents near-duplicate chunks from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the FastEmbed cache path to `/opt/raphael-rag/cache`, configures the collection name (`homelab_knowledge`) and model (`BAAI/bge-small-en-v1.5`), and ensures the Qdrant client connects to `http://localhost:6333`.

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│  Orin Nano                                              │
│                                                         │
│  ┌──────────────┐    ┌───────────────────────────────┐  │
│  │  Qdrant      │◄───│  Raphael RAG (FastAPI)        │  │
│  │  :6333       │    │  server.py                    │  │
│  │  localhost   │    │  ┌─────────────────────────┐  │  │
│  └──────────────┘    │  │ FastEmbed               │  │  │
│                      │  │ BAAI/bge-small-en-v1.5  │  │  │
│                      │  │ cache: /opt/raphael-rag │  │  │
│                      │  └─────────────────────────┘  │  │
│                      └───────────────────────────────┘  │
│                                                         │
│  Consumers: sync_rag.py, _wiki_planner.py              │
└─────────────────────────────────────────────────────────┘
```

### Key Integration Points

| Consumer | How It Uses RAG |
|----------|----------------|
| **`sync_rag.py`** | Pushes documentation chunks to `/index` for re-indexing |
| **`_wiki_planner.py`** | Queries `/search` with RAG queries like `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` to retrieve relevant context for wiki page generation |

### Point Structure in Qdrant

Each indexed chunk is stored as a `PointStruct` with:

- **ID**: MD5 hash of `"{source}:{path}:{chunk_index}"`
- **Vector**: 384-dim embedding from FastEmbed
- **Payload**: `source`, `path`, `chunk` (index), `hash` (SHA-256 of normalized text), `text` (raw chunk content)

### Idempotent Indexing

The `/index` endpoint deletes existing points for a given `(source, path)` pair before upserting new chunks — unless `reset: true` is passed, which drops and recreates the entire collection. This ensures re-indexing a document doesn't create duplicates.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael RAG (FastAPI) | 8002 | HTTP |
| Qdrant | 6333 | HTTP (localhost only) |

The RAG server communicates with Qdrant exclusively over localhost, keeping vector traffic off the network. External consumers hit the FastAPI endpoints on port 8002.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:05 UTC.*
