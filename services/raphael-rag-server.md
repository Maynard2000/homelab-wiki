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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following block to preserve context.
- **Size target**: Chunks aim for ~900 characters with 140-character overlap between consecutive chunks.
- **Oversized blocks**: Blocks exceeding the size limit are split using a sliding window (`step = size - overlap`).

### Deduplication at Search Time

The `/search` endpoint retrieves `limit * 2` raw hits from Qdrant, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages from crowding results.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache`, configures the collection name (`homelab_knowledge`), model name (`BAAI/bge-small-en-v1.5`), and ensures Qdrant is reachable at `http://localhost:6333`. The collection is created with `VectorParams(size=384, distance=Distance.COSINE)` if it does not already exist.

### Data Flow

```
┌─────────────────┐       POST /index        ┌──────────────────────┐
│  sync_rag.py    │ ──────────────────────▶  │  RAG Server (FastAPI) │
│  (lab-runner)   │   docs: [{source,        │  Port 8002            │
│                 │    path, text}]          │                        │
└─────────────────┘                          │  1. chunk_markdown()  │
                                             │  2. embed via FastEmbed│
                                             │  3. upsert → Qdrant   │
                                             └──────────┬────────────┘
                                                        │
                                                        ▼
                                             ┌──────────────────────┐
                                             │  Qdrant (localhost)   │
                                             │  Port 6333            │
                                             │  Collection:          │
                                             │  homelab_knowledge    │
                                             │  384-dim, cosine      │
                                             └──────────▲────────────┘
                                                        │
┌─────────────────┐       POST /search       ┌─────────┴────────────┐
│  Wiki Planner   │ ──────────────────────▶  │  RAG Server           │
│  (_wiki_planner │   query: "...",          │  1. embed query       │
│   .py)          │   limit: 5               │     (BGE prefix)      │
│                 │ ◀──────────────────────  │  2. query_points()    │
│                 │   {results: [...]}       │  3. dedup & rank      │
└─────────────────┘                          └────────────────────────┘
```

### Point Structure in Qdrant

Each indexed chunk is stored as a `PointStruct` with:

| Field | Value |
|-------|-------|
| **id** | MD5 of `"{source}:{path}:{chunk_index}"` |
| **vector** | 384-dim embedding from FastEmbed |
| **payload.source** | Repository name (e.g., `homelab-iac`) |
| **payload.path** | File path within the repo |
| **payload.chunk** | Chunk index within the document |
| **payload.hash** | 16-char SHA-256 of normalized text (for dedup) |
| **payload.text** | The raw chunk text |

### Integration with Wiki Planner

The `_wiki_planner.py` tool references the RAG service with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, confirming the service listens on **port 8002** and communicates with Qdrant on **port 6333**. The planner also watches `sync_rag.py` and RAG-related playbooks for changes, triggering re-indexing when documentation updates.

### Idempotent Indexing

The `/index` endpoint deletes existing points for a given `(source, path)` pair before upserting new chunks — unless `reset: true` is passed, which drops and recreates the entire collection. This ensures re-indexing a file never produces stale duplicates.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:59 UTC.*
