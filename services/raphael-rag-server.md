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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. Model weights are cached at `/opt/raphael-rag/cache` so they survive restarts without re-downloading. Each document is chunked using a Markdown-aware splitter (`chunk_markdown`) that respects heading boundaries, targets ~900-character chunks with 140-character overlap, and handles oversized blocks via sliding-window splitting.

### Chunking & Deduplication

Before embedding, each chunk is hashed (SHA-256 of whitespace-normalized text) and stored as a `hash` field in the Qdrant payload. When re-indexing a document (without `reset`), the server first deletes all existing points for that `source`/`path` pair via a filtered delete, preventing stale duplicates.

### Vector Store (Qdrant)

Qdrant runs locally on `localhost:6333`. The collection `homelab_knowledge` is auto-created on startup if it doesn't exist, configured for 384-dimensional vectors with cosine distance. Each point carries a payload with `source`, `path`, `chunk` index, `hash`, and the raw `text`.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Copies `server.py` to the Orin Nano.
2. Configures a **systemd unit** (`raphael-rag.service`) to run the FastAPI app.
3. Ensures the model cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

```
Wiki/Doc Source
      │
      ▼
POST /index  ──►  chunk_markdown()  ──►  FastEmbed (BGE)  ──►  Qdrant upsert
                                                                    │
                                                                    ▼
User Query  ──►  POST /search  ──►  embed query  ──►  Qdrant query_points  ──►  ranked results
```

1. **Indexing:** A caller (e.g., wiki planner or `wiki_write` hook) sends documents to `POST /index`. The server chunks, embeds, and upserts into Qdrant.
2. **Retrieval:** Raphael's orchestrator or tools call `POST /search` with a natural-language query. The server embeds the query (prefixed with the BGE search instruction), performs a nearest-neighbor search, and returns the top-k passages with metadata.

### Key Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Uptime & point count |
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic retrieval |

All served on the Orin Nano's local interface; Qdrant is accessed at `localhost:6333`.

### Relationship to Other Components

- **Orchestrator:** The 4-zone KV cache architecture and thread lifecycle (commit `350d283`) consume RAG search results to ground LLM responses with relevant homelab context.
- **Wiki Guard:** The `_wiki_guard` linter (commit `c1c32d0`) enforces formatting rules; indexed wiki pages feed into the RAG collection.
- **Future Upgrade Path:** The semantic-vector-rag plan envisions embedding on `z170n` (`192.168.1.103`) and a sqlite-vec store on `sandbox` (`192.168.1.99`) with a Git post-commit auto-sync hook, but the current production deployment remains on Orin Nano with Qdrant.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:27 PM EST.*
