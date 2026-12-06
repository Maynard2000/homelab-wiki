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

Raw Qdrant results are fetched at `limit × 2`, then deduplicated by content hash (SHA-256 of whitespace-normalized text, truncated to 16 characters). This prevents near-duplicate passages from crowding out distinct results.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the Qdrant collection is created at startup via the `ensure_collection()` function.

### Data Flow

```
Document Source (homelab-iac, wiki pages)
        │
        ▼
  POST /index  ──►  chunk_markdown()  ──►  FastEmbed (BGE)  ──►  Qdrant upsert
        │                                                              │
        │  reset=true: delete_collection + recreate                   │
        │  reset=false: _delete_doc_points (per source+path filter)   │
        ▼                                                              ▼
  POST /search  ◄──  embed query with BGE prefix  ◄──  Qdrant query_points
        │
        ▼
  Deduplicated ranked results (score, source, path, text)
```

### Point Identity & Idempotency

Each chunk's Qdrant point ID is an MD5 hash of `"{source}:{path}:{chunk_index}"`. This means re-indexing the same document at the same path produces deterministic IDs, enabling clean upserts. Before inserting new chunks for a document (when `reset=false`), the server calls `_delete_doc_points()` which filters Qdrant by matching both `source` and `path` fields, removing stale chunks before fresh ones are written.

### Port & Network Topology

| Service | Port | Protocol |
|---------|------|----------|
| RAG Server (FastAPI) | `8002` | HTTP |
| Qdrant | `6333` | HTTP (localhost only) |

The RAG server connects to Qdrant via `http://localhost:6333` — both run on the same Orin Nano node. External consumers (wiki planner, lab-runner) reach the RAG server on port `8002`.

### Consumer Integration

The `_wiki_planner.py` tool references the RAG service with the query pattern `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches for changes in `sync_rag.py` and related playbooks. The `sync_rag.py` tool (referenced in lab-runner) is responsible for pushing document content to the `/index` endpoint, keeping the knowledge base current as the homelab evolves.

### Startup Sequence

1. Ansible playbook deploys `server.py` and sets environment variables.
2. On process start, `ensure_collection()` checks if `homelab_knowledge` exists in Qdrant; if not, it creates it with 384-dim cosine vector config.
3. FastEmbed loads (or retrieves from cache) the BGE model.
4. The FastAPI app begins serving on port `8002`.
5. External tools call `POST /index` to populate the collection, then `POST /search` for retrieval.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:01 UTC.*
