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
- **Size target**: ~900 characters per chunk with ~140 characters of overlap between consecutive chunks.
- **Oversized blocks**: If a single block exceeds the size limit, it is split using a sliding window (`size - overlap` step), ensuring no content is lost.

### Deduplication at Search Time

The `/search` endpoint fetches `limit * 2` raw hits from Qdrant, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-identical passages (e.g., from overlapping chunks or re-indexed documents) from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading weights at runtime.

### Port & Network Layout

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG** | `8002` | FastAPI sidecar (inferred from wiki planner config) |
| **Qdrant** | `6333` | Vector database, localhost only |

The RAG server connects to Qdrant via `http://localhost:6333` — both run on the same Orin Nano node, so no cross-network latency is introduced.

### Data Flow

```
┌──────────────────┐   POST /index    ┌──────────────────┐
│  sync_rag.py     │ ──────────────►  │  RAG server.py   │
│  (lab-runner)    │                  │  port 8002       │
└──────────────────┘                  └────────┬─────────┘
                                              │ upsert vectors
                                              ▼
                                     ┌──────────────────┐
                                     │  Qdrant :6333    │
                                     │  homelab_knowledge│
                                     └──────────────────┘
                                              ▲
                                              │ query_points
                                     ┌────────┴─────────┐
                                     │  RAG server.py   │
                                     │  POST /search    │
                                     └──────────────────┘
                                              ▲
                                              │
                                     ┌────────┴─────────┐
                                     │  Wiki Planner /  │
                                     │  Lab-Runner      │
                                     └──────────────────┘
```

1. **Indexing**: The lab-runner tool `sync_rag.py` sends documents to `POST /index`. Each document is chunked, embedded with FastEmbed, and upserted into Qdrant with a deterministic MD5-based point ID derived from `source:path:chunk_index`.
2. **Querying**: The wiki planner (`_wiki_planner.py`) issues `POST /search` with a natural-language query. The server embeds it with the BGE prefix, retrieves the top hits from Qdrant, deduplicates, and returns ranked passages.
3. **Reset/Rebuild**: Passing `"reset": true` to `/index` deletes the entire `homelab_knowledge` collection and recreates it — useful for full re-indexing after schema or model changes.

### Point Structure in Qdrant

Each indexed chunk is stored as a `PointStruct` with:

| Field | Value |
|-------|-------|
| `id` | MD5 hex of `"{source}:{path}:{chunk_index}"` |
| `vector` | 384-dim float list from FastEmbed |
| `payload.source` | Document source identifier |
| `payload.path` | File path within the source |
| `payload.chunk` | Chunk ordinal index |
| `payload.hash` | 16-char SHA-256 of normalized text (for dedup) |
| `payload.text` | Raw chunk text |

### Relationship to Other Orin Nano Services

The Orin Nano also hosts the **TTS adapter** (`tts_adapter_server.py`, titled "Raphael GPT-SoVITS Sidecar") on a separate port. Both services follow the same architectural pattern: a lightweight FastAPI sidecar that wraps a heavier backend (Qdrant for RAG, GPT-SoVITS for TTS) and exposes a clean HTTP API for the rest of the homelab to consume.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:06 UTC.*
