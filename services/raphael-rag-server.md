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
- **Oversized block handling**: Blocks exceeding the target size are split with a sliding window (`step = size - overlap`), ensuring no content is lost and context bleeds across boundaries.

### Deduplication at Search Time

The `/search` endpoint queries Qdrant for `limit * 2` raw hits, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages (e.g., from overlapping chunks) from crowding the result set.

### Point ID Strategy

Each indexed chunk gets a deterministic MD5-based ID derived from `source:path:chunk_index`. This means re-indexing the same document at the same chunk index overwrites the previous point rather than creating duplicates.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading weights at runtime.

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────┐
│  Orin Nano                                              │
│                                                         │
│  sync_rag.py ──POST /index──▶ server.py (FastAPI)      │
│                                     │                   │
│                                     ▼                   │
│                              chunk_markdown()           │
│                                     │                   │
│                                     ▼                   │
│                         FastEmbed (BGE-small-en-v1.5)   │
│                          384-dim vectors                │
│                                     │                   │
│                                     ▼                   │
│                         Qdrant :6333 (localhost)        │
│                         collection: homelab_knowledge   │
│                                     ▲                   │
│                                     │                   │
│  wiki_planner ──POST /search────────┘                   │
│  (lab-runner)                                          │
└─────────────────────────────────────────────────────────┘
```

### Port & Network Layout

| Service | Port | Binding |
|---------|------|---------|
| RAG Server (FastAPI) | `8002` | Orin Nano |
| Qdrant | `6333` | localhost only |

The wiki planner configuration in `_wiki_planner.py` confirms the RAG service is referenced with port `8002` and Qdrant on `6333`.

### Indexing Flow (Write Path)

1. **`sync_rag.py`** (in `lab-runner/tools/`) sends documents to `POST /index` with `source`, `path`, and `text` fields.
2. If `reset: true` is passed, the entire collection is deleted and recreated before indexing.
3. For normal indexing, `_delete_doc_points()` removes any existing points matching the same `source` + `path` pair (via a Qdrant filter), ensuring idempotent re-indexing.
4. Each document is chunked, embedded, and upserted as a `PointStruct` with payload fields: `source`, `path`, `chunk` (index), `hash` (normalized text hash), and `text` (raw chunk).

### Search Flow (Read Path)

1. A consumer (e.g., the wiki planner) sends `POST /search` with a query string.
2. The query is prefixed with the BGE query prefix and embedded into a 384-dim vector.
3. Qdrant returns the top `limit * 2` nearest points by cosine similarity.
4. Results are deduplicated by content hash and truncated to the requested limit.
5. Each result includes: `score` (rounded to 4 decimals), `source`, `path`, and `text`.

### Relationship to Other Raphael Services

The RAG server is a **sidecar** — it does not expose a user-facing UI. It is consumed programmatically by:

- **`sync_rag.py`** — pushes documentation into the index.
- **`_wiki_planner.py`** — queries the index to generate wiki page drafts with relevant context. The planner's RAG query for this service specifically searches for `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, demonstrating how the service self-documents within the knowledge base.

The service runs alongside other Orin Nano sidecars (TTS adapter on port `9880`, STT services) but maintains no direct coupling — it communicates only with its local Qdrant instance and accepts HTTP requests from other nodes or tools.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:45 AM EST.*
