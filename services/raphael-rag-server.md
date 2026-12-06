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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following paragraph to preserve context.
- **Size target**: ~900 characters per chunk with 140-character overlap to avoid losing information at boundaries.
- **Oversized blocks**: If a single block exceeds the size target, a sliding-window split is applied with a step size of `size - overlap` (760 characters).

### Deduplication (`/search`)

Raw Qdrant results are fetched at `limit × 2`, then deduplicated by a **16-character SHA-256 hash** of the chunk text (with whitespace normalized). This prevents near-duplicate passages from crowding the results. The loop stops as soon as `limit` unique results are collected.

### Point ID & Payload Strategy (`/index`)

Each chunk is stored as a Qdrant `PointStruct` with:

| Field | Value |
|-------|-------|
| **ID** | MD5 hash of `{source}:{path}:{chunk_index}` — deterministic, so re-indexing the same document overwrites rather than duplicates |
| **Vector** | 384-dim embedding from FastEmbed |
| **Payload** | `source`, `path`, `chunk` index, `hash` (normalized SHA-256), `text` (raw chunk) |

Before upserting, the server calls `_delete_doc_points(source, path)` to remove any existing points for that document (unless `reset=True`, which drops the entire collection). This ensures clean incremental updates.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache` so the embedding model is cached locally and doesn't re-download on every restart. The playbook ensures the Qdrant client connects to `http://localhost:6333`.

### Collection Bootstrap

On startup, `ensure_collection()` runs immediately (called at module level, not in a startup event). It checks whether `homelab_knowledge` exists in Qdrant; if not, it creates the collection with:

- **Vector size**: 384
- **Distance metric**: Cosine

This means the server is self-healing — if Qdrant is restarted or the collection is dropped, the next server start recreates it.

### Data Flow

```
┌──────────────────┐     POST /index      ┌──────────────────┐
│  sync_rag.py     │ ──────────────────▶  │  RAG Server      │
│  (lab-runner)    │  {docs: [...]}       │  (FastAPI)       │
└──────────────────┘                      │                  │
                                          │  chunk_markdown  │
                                          │  FastEmbed       │
                                          │  Qdrant upsert   │
                                          └───────┬──────────┘
                                                  │
                                                  ▼
                                          ┌──────────────────┐
                                          │  Qdrant :6333    │
                                          │  homelab_knowledge│
                                          └───────┬──────────┘
                                                  │
┌──────────────────┐     POST /search     │       │
│  Wiki Planner    │ ──────────────────▶  │  query_points     │
│  (_wiki_planner) │  {query, limit}      │  dedup + rank     │
└──────────────────┘                      └──────────────────┘
```

The **wiki planner** (`_wiki_planner.py`) references the RAG service with a configured query like `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, indicating the RAG server listens on **port 8002** and Qdrant on **port 6333**. The planner also watches for changes in `sync_rag.py` and RAG-related playbooks, triggering re-indexing when documentation changes.

### Key Ports

| Service | Port | Protocol |
|---------|------|----------|
| RAG Server (FastAPI) | `8002` | HTTP |
| Qdrant | `6333` | HTTP |

### Relationship to Other Orin Nano Services

The RAG server runs alongside the **TTS adapter** (`tts_adapter_server.py`) on the same Orin Nano node. Both are FastAPI sidecars with `/health` endpoints and are deployed via Ansible playbooks. The TTS adapter uses GPT-SoVITS on port `9880`, while the RAG server uses Qdrant on port `6333` — they are independent services with no direct dependency on each other, sharing only the node's resources.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:59 UTC.*
