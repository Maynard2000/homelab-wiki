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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following block so they never become orphaned fragments.
- **Target chunk size**: 900 characters with 140-character overlap between consecutive chunks.
- **Oversized blocks**: If a single block exceeds the target size, it is split using a sliding window (`step = size - overlap`), ensuring no content is lost at boundaries.

### Deduplication at Search Time

The `/search` endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages (e.g., from overlapping chunks) from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache` and deploys the `server.py` application. The collection is auto-created at startup via `ensure_collection()` — if `homelab_knowledge` does not exist in Qdrant, it is created with 384-dim cosine-distance vectors.

### Port Map

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG (FastAPI)** | `8002` | HTTP API for indexing and search |
| **Qdrant** | `6333` | Local vector database (same host) |

The RAG server connects to Qdrant at `http://localhost:6333` — no external network dependency for vector storage.

### Data Flow: Indexing

```
Client → POST /index {docs: [{source, path, text}], reset: false}
  → chunk_markdown(text) splits into ~900-char chunks
  → Each chunk prefixed with [source/path]
  → FastEmbed embeds chunk → 384-dim vector
  → Point ID = MD5(source:path:chunk_index)
  → Payload stored: source, path, chunk index, hash, text
  → qdrant.upsert() writes points
```

Before upserting, `_delete_doc_points()` removes any existing points for the same `source` + `path` pair using a Qdrant filter, ensuring idempotent re-indexing without duplicates.

### Data Flow: Searching

```
Client → POST /search {query: "...", limit: 5}
  → BGE query prefix prepended to query string
  → FastEmbed embeds query → 384-dim vector
  → qdrant.query_points(limit=10, with_payload=True)
  → Deduplicate by content hash
  → Return top-N results with score, source, path, text
```

### Integration with Lab-Runner

The wiki planner (`_wiki_planner.py`) references the RAG service with the query hint `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches for changes in `sync_rag.py` and related playbooks. The `sync_rag.py` tool (referenced in lab-runner) is responsible for pushing documentation content to the `/index` endpoint, keeping the vector store in sync with the homelab's wiki and configuration files.

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Local Qdrant on same node** | Eliminates network latency for vector queries; the Orin Nano handles both embedding and retrieval locally |
| **BGE-small-en-v1.5** | Small model (384 dims) that runs efficiently on edge hardware while maintaining strong retrieval quality |
| **Content-hash dedup** | Overlapping chunks can produce near-identical passages; hash-based dedup keeps results clean |
| **Idempotent indexing** | Delete-then-upsert per document path means re-running the indexer never creates duplicates |
| **Reset flag** | Allows full collection rebuild when the schema or chunking strategy changes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:11 PM EST.*
