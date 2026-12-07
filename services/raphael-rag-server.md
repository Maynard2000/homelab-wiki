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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the next block to preserve context.
- **Size-bounded packing**: Merged blocks are accumulated up to a target of **900 characters**. If a single block exceeds that size, it is split with a **140-character overlap** to avoid losing meaning at boundaries.
- **Default parameters**: `size=900`, `overlap=140`.

### Deduplication at Search Time

The `/search` endpoint retrieves `limit * 2` raw hits from Qdrant, then deduplicates by a **16-character SHA-256 hash** of each chunk's text. This prevents near-duplicate passages (e.g., from re-indexed documents) from crowding the result set.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache` and configures the collection name (`homelab_knowledge`) and model (`BAAI/bge-small-en-v1.5`). The playbook ensures the FastAPI app, its dependencies, and the model cache directory are in place.

### Port & Network Topology

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Server** | `8002` | FastAPI HTTP API (inferred from wiki planner config) |
| **Qdrant** | `6333` | Local vector database (localhost only) |

The RAG server connects to Qdrant via `http://localhost:6333` — no external exposure. The FastAPI app itself listens on port **8002** (referenced in the wiki planner's RAG query: `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`).

### Data Flow

```
┌─────────────────┐       POST /index        ┌──────────────────┐
│  sync_rag.py    │ ──────────────────────▶  │  RAG Server      │
│  (lab-runner)   │   docs: [{source,        │  (port 8002)     │
│                 │    path, text}]          │                  │
└─────────────────┘                          │  1. chunk_markdown│
                                             │  2. embed (BGE)   │
                                             │  3. upsert ───────┼──▶ Qdrant :6333
                                             │                   │    (homelab_knowledge)
                                             └──────────────────┘
                                                      ▲
┌─────────────────┐       POST /search       │        │
│  Wiki Planner   │ ──────────────────────▶  │  query_points
│  (_wiki_planner │   query: "..."           │  (cosine sim)
│   .py)          │ ◀────────────────────── │
└─────────────────┘   results: [{score,      │
                       source, path, text}]  │
                                             └──────────────────┘
```

1. **Indexing**: The `sync_rag.py` tool (in `lab-runner/tools/`) sends documents to `POST /index`. The server chunks each document, embeds chunks with BGE, and upserts into Qdrant. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`.
2. **Querying**: The wiki planner (`_wiki_planner.py`) or other consumers send queries to `POST /search`. The server embeds the query (with BGE prefix), retrieves nearest neighbors from Qdrant, deduplicates, and returns ranked results.
3. **Incremental updates**: On non-reset indexing, the server deletes existing points for a given `source`/`path` pair before upserting new chunks — ensuring documents stay current without full re-indexing.

### Point Structure in Qdrant

Each vector point stores:

| Field | Purpose |
|-------|---------|
| `id` | MD5 of `source:path:chunk_index` (deterministic, idempotent upserts) |
| `vector` | 384-dim float list from BGE embedding |
| `payload.source` | Repository or document source identifier |
| `payload.path` | File path within the source |
| `payload.chunk` | Chunk index within the document |
| `payload.hash` | 16-char SHA-256 of normalized text (for dedup) |
| `payload.text` | The raw chunk text (returned in search results) |

### Integration with Wiki Planner

The `_wiki_planner.py` tool references the RAG server as a knowledge source for generating service deep-dives. It issues RAG queries like `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches for changes in `sync_rag.py`, `rag`, and `qdrant`-related files to trigger re-indexing and documentation updates.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:59 AM EST.*
