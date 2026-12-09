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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. The model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). Each document chunk is prefixed with its source path (e.g., `[wiki.home/services/semantic-vector-rag.md]`) before embedding, giving the vector spatial context about its origin.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It intelligently merges short blocks (headings, separators) with their following content to preserve semantic coherence. Oversized blocks are split with a sliding window.

### Vector Store

Qdrant runs locally on the Orin Nano at `localhost:6333`. The collection `homelab_knowledge` uses 384-dimensional vectors with cosine distance. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts. A `_delete_doc_points()` helper removes stale points for a given source/path before re-indexing.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Copies `server.py` to the Orin Nano.
2. Configures a **systemd unit** (`raphael-rag.service`) to run the FastAPI app.
3. Ensures the model cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

```
Wiki Editor / wiki_write
        │
        ▼
  POST /index  ──►  chunk_markdown()  ──►  FastEmbed (BGE)  ──►  Qdrant upsert
        │                                                              │
        │         ┌──────────────────────────────────────────────────┘
        ▼         ▼
  POST /search  ──►  embed query  ──►  Qdrant query_points  ──►  ranked results
        │
        ▼
  Raphael orchestrator consumes results for context-aware tool calls
```

### Key Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Liveness & point count |
| `/index` | POST | Ingest or rebuild docs |
| `/search` | POST | Semantic retrieval |

All served on the Orin Nano's local interface; Qdrant communicates over `localhost:6333`.

### Integration with the Broader Architecture

The RAG server replaces the older exact keyword/regex matching approach (which required SSH grep over nodes). By providing semantic vector retrieval, Raphael can find relevant runbooks by concept without filling the 24,576-token context window with raw file contents. The orchestrator calls `/search` to pull only the most relevant passages, keeping context tight and actionable.

### Recent Changes

Recent commits have focused on:
- **Orchestrator**: 4-zone KV cache architecture and context-aware `create_tool` gating.
- **Harness**: Capping consecutive tool parse/lint errors at 2 retries for resilience.
- **Wiki guard**: Centralized path/markdown linting, mobile table enforcement (max 4 columns), and defensive tool JSON/Markdown parsing with error recovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:21 AM EST.*
