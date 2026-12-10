# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is designed to be consumed by other Raphael components (wiki planner, lab-runner tools) that need context-aware answers from indexed knowledge bases.

---

## 1. What Is Installed & Configured

| Component | Detail |
|-----------|--------|
| **Node** | `orin-nano` |
| **Framework** | FastAPI (Python) |
| **Embedding Model** | `BAAI/bge-small-en-v1.5` via FastEmbed |
| **Vector DB** | Qdrant (`localhost:6333`) |
| **Collection** | `homelab_knowledge` — 384-dim, cosine |
| **Model Cache** | `/opt/raphael-rag/cache` |
| **Deployment** | Ansible: `deploy-orin-rag.yml` |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name (`orin-nano`), model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the nearest vectors, and returns ranked passages with scores, source, and path.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. Model weights are cached at `/opt/raphael-rag/cache` so they survive restarts without re-downloading. Each document is chunked using a Markdown-aware splitter (900-char target, 140-char overlap) that respects heading boundaries and merges short blocks.

### Chunking & Dedup Logic

- `chunk_markdown()` splits on double newlines, merges orphaned headings, and applies sliding-window overlap for oversized blocks.
- Each chunk is hashed (SHA-256 of whitespace-normalized text) and stored as a `hash` field in the Qdrant payload for deduplication.
- Before upserting, `_delete_doc_points()` removes any existing points for the same `source`/`path` pair, ensuring idempotent re-indexing.

### Qdrant Vector Store

Qdrant runs locally on the Orin Nano at `localhost:6333`. The collection `homelab_knowledge` uses 384-dimensional vectors with cosine distance. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making re-indexing predictable.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (in `homelab-iac`) handles:

- Writing `server.py` to the Orin Nano
- Configuring a **systemd unit** (`raphael-rag.service`) to run the FastAPI app
- Ensuring the model cache directory exists at `/opt/raphael-rag/cache`

### Data Flow

```
Wiki pages / runbooks
        │
        ▼
  POST /index  ──►  chunk_markdown()  ──►  FastEmbed (BGE)  ──►  Qdrant upsert
        │                                                              │
        │         ┌──────────────────────────────────────────────────┘
        ▼         ▼
  POST /search  ──►  embed query  ──►  Qdrant query_points  ──►  ranked results
```

1. **Indexing:** External tools (wiki planner, `wiki_write` hooks) POST document batches to `/index`. The server chunks, embeds, and upserts into Qdrant.
2. **Retrieval:** Raphael's wiki planner or lab-runner tools POST a natural-language query to `/search`. The server embeds the query with the BGE search prefix, performs a nearest-neighbor lookup, and returns ranked passages with source attribution.

### Key Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Uptime & point count |
| `/index` | POST | Batch upsert documents |
| `/search` | POST | Semantic retrieval |

All served on the Orin Nano's local interface; Qdrant communicates over `localhost:6333`.

### Relationship to Other Services

- **TTS Adapter** (`tts_adapter_server.py`) also runs on the Orin Nano but serves voice synthesis via GPT-SoVITS on port `9880`—entirely separate from the RAG pipeline.
- The RAG server replaces the older keyword/regex `wiki_search` approach, enabling concept-level retrieval without exhausting the 24,576-token context window.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:45 AM EST.*
