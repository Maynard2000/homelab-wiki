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

The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors. At index time, each chunk is prefixed with its source/path for context. At query time, the BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to improve retrieval quality — this is a requirement of the BGE model family.

### Markdown Chunking (`chunk_markdown`)

Documents are split intelligently:

- **Block-aware**: Headings and short blocks are merged with the following paragraph to preserve context.
- **Size target**: ~900 characters per chunk with 140-character overlap to avoid losing information at boundaries.
- **Oversized blocks**: Sliding-window split with the configured step size.

### Deduplication (`/search`)

Raw Qdrant results are fetched at `limit × 2`, then deduplicated by a SHA-256 hash of normalized whitespace text. This prevents near-identical chunks from crowding results.

### Qdrant Integration

- Connects to `http://localhost:6333` (same-node Qdrant instance).
- On startup, `ensure_collection()` creates the collection if it doesn't exist.
- Point IDs are deterministic MD5 hashes of `source:path:chunk_index`.
- Payloads store: `source`, `path`, `chunk` index, `hash`, and full `text`.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`
2. Defines the collection name (`homelab_knowledge`) and model (`BAAI/bge-small-en-v1.5`)
3. Ensures the Qdrant collection exists with 384-dim cosine vectors
4. Runs the FastAPI app (likely via uvicorn/systemd, though the playbook handles environment setup)

### Port Map

| Service | Port | Role |
|---------|------|------|
| Raphael RAG Server | **8002** | API endpoint for indexing & search |
| Qdrant | **6333** | Vector storage & similarity search |

### Data Flow

```
┌─────────────────┐       POST /index        ┌──────────────────┐
│  sync_rag.py    │ ──────────────────────▶  │  RAG Server      │
│  (lab-runner)   │   docs: [{source,        │  (FastAPI:8002)  │
└─────────────────┘    path, text}]          └────────┬─────────┘
                                                      │
                                            chunk → embed → upsert
                                                      │
                                                      ▼
                                             ┌──────────────────┐
                                             │  Qdrant (:6333)  │
                                             │  homelab_knowledge│
                                             └──────────────────┘
                                                      ▲
                                                      │ query_points
┌─────────────────┐       POST /search        ┌──────┴───────────┐
│  Wiki Planner / │ ──────────────────────▶  │  RAG Server       │
│  Other callers  │   {query, limit}         │  (embed + search) │
└─────────────────┘   ◀── {results: [...]}   └──────────────────┘
```

### Integration with Lab-Runner

The **wiki planner** (`_wiki_planner.py`) references the RAG service with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches files like `sync_rag.py` for changes. The sync tool (`sync_rag.py`) is responsible for pushing updated documentation to the `/index` endpoint, keeping the vector store current with the latest wiki and config changes.

### Key Design Decisions

- **Local Qdrant**: Runs on the same Orin Nano node — no network hop, low latency.
- **Deterministic IDs**: MD5 of source/path/index means re-indexing the same document overwrites cleanly without duplicates.
- **Per-document delete before upsert**: Unless `reset=True`, existing points for a given source/path are deleted before new ones are inserted — enabling incremental updates.
- **BGE query prefix**: Ensures the embedding model correctly interprets queries vs. passages, improving retrieval precision.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:59 UTC.*
