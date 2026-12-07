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
- **Size-bounded packing**: Blocks are greedily packed into chunks up to **900 characters** with a **140-character overlap** between consecutive chunks.
- **Sliding window for oversized blocks**: If a single block exceeds 900 characters, it is split using a sliding window with `step = size - overlap`, ensuring no context is lost at boundaries.

### Deduplication at Search Time

The `/search` endpoint retrieves `limit * 2` raw hits from Qdrant, then deduplicates by a **16-character SHA-256 hash** of each chunk's text. This prevents near-duplicate passages (from overlapping chunks or re-indexed documents) from crowding the result set. Results are returned ranked by cosine similarity score, rounded to four decimal places.

### Document Deletion (`_delete_doc_points`)

Before re-indexing a document (unless `reset=True`), the server deletes all existing points for that `source`/`path` pair using a Qdrant `FilterSelector`. This ensures stale chunks don't linger after edits.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It sets the environment variable `FASTEMBED_CACHE_PATH=/opt/raphael-rag/cache` so the embedding model is cached locally and doesn't re-download on every restart. The playbook also ensures the Qdrant collection is created with the correct vector configuration (384 dimensions, cosine distance) at startup via the `ensure_collection()` function, which runs at module import time.

### Port & Network Topology

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Server** | `8002` | FastAPI sidecar (inferred from wiki planner config) |
| **Qdrant** | `6333` | Local vector database on the same node |

The RAG server connects to Qdrant via `http://localhost:6333`, meaning both services run on the same Orin Nano node. No external network exposure is required for the vector store.

### Data Flow

```
┌──────────────────────────────────────────────────────────┐
│  Orin Nano                                               │
│                                                          │
│  ┌─────────────┐    POST /index     ┌───────────────┐   │
│  │  sync_rag.py │ ────────────────► │  RAG Server    │   │
│  │  (lab-runner)│                   │  (FastAPI:8002)│   │
│  └─────────────┘                   └───────┬───────┘   │
│                                            │            │
│                                   embed via│            │
│                                   FastEmbed│            │
│                                            ▼            │
│                                   ┌───────────────┐     │
│                                   │  Qdrant:6333  │     │
│                                   │  homelab_     │     │
│                                   │  knowledge    │     │
│                                   └───────────────┘     │
└──────────────────────────────────────────────────────────┘
```

1. **Indexing**: The `sync_rag.py` tool (referenced in the wiki planner config) sends documents to `POST /index`. The server chunks, embeds, and upserts into Qdrant.
2. **Querying**: Other Raphael components (wiki planner, lab-runner tools) send queries to `POST /search` and receive ranked, deduplicated passages.
3. **Health monitoring**: `GET /health` provides a lightweight status check including the live point count.

### Point ID Strategy

Each point's ID is a deterministic MD5 hash of `{source}:{path}:{chunk_index}`, ensuring idempotent upserts — re-indexing the same document at the same chunk index overwrites rather than duplicates.

### Integration with Wiki Planner

The wiki planner (`_wiki_planner.py`) references the RAG server with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches for changes in `sync_rag.py`, `rag`, and `qdrant`-related files. This confirms the RAG server is a first-class knowledge source for automated documentation generation across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:52 AM EST.*
