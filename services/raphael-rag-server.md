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
| **Model Cache** | `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var) |
| **Deployment** | Ansible playbook: `deploy-orin-rag.yml` |
| **Node** | Orin Nano |
| **App Title** | `Raphael RAG Sidecar (Orin Nano)` |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name (`orin-nano`), model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix, queries Qdrant for the nearest vectors, deduplicates results by content hash, and returns ranked passages with scores.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model produces **384-dimensional vectors**. At index time, each chunk is prefixed with its source/path for context (e.g., `[homelab-iac/server.py]\n<chunk text>`). At query time, the BGE query prefix is prepended:

```
"Represent this sentence for searching relevant passages: "
```

This prefix is a requirement of the BGE model family to improve retrieval quality — without it, query-to-document similarity scores degrade significantly.

### Markdown Chunking (`chunk_markdown`)

Documents are split intelligently rather than naively by character count:

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following block so they never become orphaned chunks.
- **Size target**: 900 characters per chunk with 140-character overlap between consecutive chunks.
- **Oversized blocks**: If a single block exceeds the size limit, it is split using a sliding window (`step = size - overlap`).

### Deduplication at Search Time

The `/search` endpoint queries Qdrant for `limit * 2` raw hits, then deduplicates by a content hash (SHA-256 of whitespace-normalized text, truncated to 16 chars). This prevents near-duplicate passages from crowding results.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes `server.py` to disk, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading weights at runtime.

### Collection Bootstrap

On startup, `ensure_collection()` runs immediately. It checks whether the `homelab_knowledge` collection exists in Qdrant; if not, it creates it with:

- **Vector size**: 384 dimensions
- **Distance metric**: Cosine similarity

This means the service is self-healing — if Qdrant is restarted or the collection is dropped, the next RAG server start recreates it.

### Data Flow: Indexing

```
Client → POST /index {docs: [{source, path, text}], reset: false}
       → chunk_markdown(text) splits into ~900-char chunks
       → Each chunk embedded via FastEmbed (BGE model)
       → Point ID = MD5 of "source:path:chunk_index"
       → Payload stores: source, path, chunk index, content hash, raw text
       → qdrant.upsert() writes all points
```

When `reset: true` is passed, the entire collection is deleted and recreated before indexing. When `reset: false`, individual documents are deleted by their `source` + `path` filter before re-inserting, enabling incremental updates without a full rebuild.

### Data Flow: Searching

```
Client → POST /search {query: "...", limit: 5}
       → Query string prefixed with BGE_QUERY_PREFIX
       → Embedded to 384-dim vector
       → qdrant.query_points(limit=10, with_payload=True)
       → Results deduplicated by content hash
       → Top N results returned with score, source, path, text
```

### Integration with Lab-Runner

The wiki planner (`_wiki_planner.py`) references the RAG service with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, indicating the RAG server listens on **port 8002** while Qdrant runs on **port 6333**. The planner also tracks `sync_rag.py` as a companion tool responsible for pushing documentation into the index.

### Port Summary

| Service | Port | Role |
|---------|------|------|
| Raphael RAG Server | `8002` | FastAPI sidecar (index + search) |
| Qdrant | `6333` | Vector storage backend |

### Key Design Decisions

1. **Local Qdrant** — No external vector DB dependency; everything runs on the Orin Nano.
2. **FastEmbed over sentence-transformers** — Lightweight, ONNX-based inference suitable for edge hardware.
3. **Content-hash deduplication** — Prevents stale or duplicate chunks from polluting search results.
4. **Incremental indexing** — Per-document delete-then-insert avoids full collection rebuilds during normal operation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:16 PM EST.*
