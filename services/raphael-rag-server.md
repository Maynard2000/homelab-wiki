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
- **Size-bounded assembly**: Merged blocks are accumulated into chunks up to **900 characters** with a **140-character overlap** between consecutive chunks.
- **Oversized block handling**: If a single block exceeds 900 characters, it is split using a sliding window with the same overlap stride, ensuring no context is lost at boundaries.

### Deduplication at Search Time

The `/search` endpoint queries Qdrant for `limit * 2` raw hits, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages (e.g., from overlapping chunks or re-indexed documents) from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading models at runtime.

### Data Flow

```
┌──────────────────────────────────────────────────────────┐
│  Orin Nano                                               │
│                                                          │
│  ┌─────────────┐    POST /index     ┌────────────────┐  │
│  │  sync_rag.py │ ────────────────► │  server.py     │  │
│  │  (lab-runner)│                   │  FastAPI       │  │
│  └─────────────┘                   │  port 8002     │  │
│                                    └───────┬────────┘  │
│                                            │            │
│         ┌──────────────────────────────────┤            │
│         │ embed (FastEmbed)                │ query      │
│         ▼                                  ▼            │
│  ┌──────────────┐              ┌────────────────┐       │
│  │ BAAI/bge-    │              │ Qdrant        │       │
│  │ small-en-v1.5│              │ localhost:6333│       │
│  │ 384-dim      │              │ collection:   │       │
│  └──────────────┘              │ homelab_      │       │
│                                │ knowledge     │       │
│                                └────────────────┘       │
└──────────────────────────────────────────────────────────┘
```

1. **Indexing**: The `sync_rag.py` tool (referenced in the wiki planner config) sends documents to `POST /index`. Each document is chunked, embedded via FastEmbed, and upserted into Qdrant with a deterministic MD5-based point ID derived from `source:path:chunk_index`.
2. **Querying**: Other Raphael components send queries to `POST /search`. The query is embedded with the BGE prefix, Qdrant returns the nearest vectors, and results are deduplicated and ranked by cosine similarity score.
3. **Point identity**: Each chunk gets a stable ID via `hashlib.md5(f"{source}:{path}:{idx}")`, enabling idempotent upserts. Before inserting new chunks for a document, `_delete_doc_points` removes any existing points matching that `source`/`path` pair (unless `reset=True` wipes the entire collection).

### Port & Service Map

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Sidecar** | `8002` | FastAPI app — indexing & search API |
| **Qdrant** | `6333` | Vector database — stores and queries embeddings |

### Integration with Wiki Planner

The `_wiki_planner.py` configuration references the RAG service with a dedicated `rag_query` targeting `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`. It watches for changes in `sync_rag.py`, `rag`, and `qdrant` files, and pulls in any Ansible playbooks matching `rag` or `orin` in their filename — ensuring the wiki page stays in sync with infrastructure changes.

### Key Design Decisions

- **Local Qdrant on localhost**: No network hop; the RAG server and Qdrant co-reside on the Orin Nano for low-latency vector lookups.
- **Cosine distance**: Chosen for semantic similarity — well-suited for normalized embedding vectors from BGE models.
- **FastEmbed over sentence-transformers**: FastEmbed provides a lightweight, ONNX-optimized runtime ideal for edge devices like the Orin Nano.
- **Model cache at `/opt/raphael-rag/cache`**: Ensures the embedding model is available offline and survives restarts without re-downloading.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:23 PM EST.*
