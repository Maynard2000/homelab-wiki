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

Raw Qdrant results are fetched at `limit × 2`, then deduplicated by content hash (SHA-256 of whitespace-normalized text, truncated to 16 hex chars). This prevents near-duplicate passages from crowding results.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache`, configures the collection name (`homelab_knowledge`) and model (`BAAI/bge-small-en-v1.5`), and ensures the FastAPI app initializes the Qdrant collection on startup via `ensure_collection()`.

### Data Flow

```
┌─────────────────┐       POST /index        ┌──────────────────┐
│  sync_rag.py    │ ──────────────────────▶  │  RAG Server      │
│  (lab-runner)   │   docs: [{source,        │  (FastAPI)       │
└─────────────────┘    path, text}]          │  Port 8002*      │
                                             └────────┬─────────┘
                                                      │ embed + upsert
                                                      ▼
                                             ┌──────────────────┐
                                             │  Qdrant          │
                                             │  localhost:6333  │
                                             │  Collection:     │
                                             │  homelab_knowledge│
                                             └──────────────────┘
                                                      ▲
┌─────────────────┐       POST /search       │        │ query_points
│  Wiki Planner   │ ──────────────────────▶  │        │
│  (_wiki_planner)│   query: "..."          └────────┘
└─────────────────┘   limit: 5
```

### Key Integration Points

| Consumer | How It Connects |
|----------|----------------|
| **`sync_rag.py`** (lab-runner tool) | Pushes indexed documents via `POST /index` |
| **`_wiki_planner.py`** | References RAG queries for wiki page generation (e.g., `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`) |
| **Monitoring** | `GET /health` returns point count for observability |

### Point Structure in Qdrant

Each indexed chunk is stored as a `PointStruct` with:
- **ID**: MD5 hash of `"{source}:{path}:{chunk_index}"`
- **Vector**: 384-dim embedding from FastEmbed
- **Payload**: `source`, `path`, `chunk` (index), `hash` (normalized content hash), `text` (raw chunk)

### Incremental Updates

When indexing without `reset`, the server calls `_delete_doc_points(source, path)` to remove existing points for that document before upserting new chunks. This ensures idempotent re-indexing without duplicates.

---

## Summary

The Raphael RAG Server is a lightweight, self-contained semantic search service. It takes markdown documentation, chunks it intelligently, embeds it locally with a small BGE model, and stores vectors in Qdrant. Other Raphael components query it for context-aware retrieval, enabling the wiki planner and lab tools to surface relevant documentation passages without needing their own embedding infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:12 UTC.*
