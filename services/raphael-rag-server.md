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
- **Size-bounded packing**: Merged blocks are accumulated until they reach the target chunk size (default **900 characters**).
- **Overlap for oversized blocks**: If a single block exceeds the chunk size, it is split with a sliding window of **140 characters** overlap, preserving context across boundaries.

### Deduplication

At index time, each chunk gets a **normalised SHA-256 hash** (whitespace-collapsed, first 16 hex chars) stored in the payload. At search time, results are deduplicated by this hash so near-identical passages don't flood the response. The search endpoint also over-fetches (`limit * 2`) to ensure enough unique results survive dedup.

### Point ID Strategy

Each point's ID is a deterministic MD5 of `"{source}:{path}:{chunk_index}"`, making re-indexing idempotent — the same document always maps to the same point IDs.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, ensures the model cache directory exists at `/opt/raphael-rag/cache`, and sets the `FASTEMBED_CACHE_PATH` environment variable so FastEmbed downloads and caches the BGE model locally rather than hitting the network on every start.

### Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│  lab-runner / sync_rag.py                                   │
│  (reads wiki .md files, POSTs to /index)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │  POST /index  {docs: [{source, path, text}]}
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  server.py  (FastAPI, Orin Nano)                            │
│                                                             │
│  1. chunk_markdown(text)  → list of ~900-char chunks        │
│  2. FastEmbed(BAAI/bge-small-en-v1.5) → 384-dim vectors    │
│  3. upsert → Qdrant collection "homelab_knowledge"          │
└──────────────────────┬──────────────────────────────────────┘
                       │  localhost:6333
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  Qdrant (vector store)                                      │
│  Collection: homelab_knowledge                              │
│  Vectors: 384-dim, cosine distance                          │
│  Payload: source, path, chunk index, hash, text             │
└─────────────────────────────────────────────────────────────┘
```

### Consumer Integration

The **wiki planner** (`lab-runner/tools/_wiki_planner.py`) references the RAG service with a query targeting `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, indicating the FastAPI app listens on **port 8002** while Qdrant runs on its default **port 6333**. The planner also watches `sync_rag.py` and any playbooks with "rag" or "orin" in the name, triggering wiki regeneration when RAG infrastructure changes.

### Key Ports Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael RAG (FastAPI) | `8002` | HTTP |
| Qdrant | `6333` | HTTP |

### Request/Response Models

| Endpoint | Request Body | Response |
|----------|-------------|----------|
| `POST /index` | `{docs: [{source, path, text}], reset: bool}` | `{"indexed": N}` |
| `POST /search` | `{query: str, limit: int}` | `{"results": [{score, source, path, text}]}` |
| `GET /health` | — | `{status, node, model, points}` |

### Idempotent Re-indexing

When `reset` is `false` (the default), the server deletes existing points for each `(source, path)` pair before inserting new chunks. This means re-running `sync_rag.py` after wiki edits cleanly replaces stale content without accumulating duplicates. When `reset` is `true`, the entire collection is dropped and recreated — useful for model upgrades or schema changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:02 UTC.*
