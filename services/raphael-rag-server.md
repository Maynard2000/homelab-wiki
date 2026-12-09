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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. Model weights are cached at `/opt/raphael-rag/cache` so they survive restarts without re-downloading. Each document is embedded with a context prefix (`[source/path]`) to improve retrieval relevance.

### Chunking Strategy (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The chunker is Markdown-aware: it keeps headings attached to their following content and avoids splitting on frontmatter boundaries. Oversized blocks are further split with a sliding window.

### Qdrant Vector Store

A local Qdrant instance at `localhost:6333` stores all embeddings in the `homelab_knowledge` collection (384-dimensional vectors, cosine distance). On startup, `ensure_collection()` auto-creates the collection if it doesn't exist. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Copies `server.py` to the Orin Nano.
2. Configures a **systemd unit** (`raphael-rag.service`) to run the FastAPI app.
3. Ensures the model cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

```
Wiki/Docs → POST /index → chunk_markdown() → FastEmbed → Qdrant upsert
User Query → POST /search → FastEmbed (BGE prefix) → Qdrant query → ranked results
```

1. **Indexing:** Wiki pages or runbooks are sent as JSON batches to `/index`. Each document is chunked, prefixed with its source path, embedded, and stored in Qdrant. Existing points for the same `source`/`path` are deleted first (unless `reset: true` wipes everything).
2. **Searching:** A query string is embedded with the BGE search prefix, then Qdrant performs an approximate nearest-neighbor lookup. Results include the score, source, path, and chunk text.

### Port & Network

| Service | Listen Address |
|---------|---------------|
| RAG API | `localhost:8000` (FastAPI default) |
| Qdrant | `localhost:6333` |

Both services run on the same node (`orin-nano`), communicating over loopback—no external network exposure required.

### Integration with Other Components

- **Orchestrator** — The 4-zone KV cache architecture and context-aware `create_tool` gate can invoke `/search` to pull relevant documentation into the LLM context window before generating responses.
- **Wiki Planner / OtterWiki** — When pages are edited, a re-indexer can push updated content to `/index`, keeping the vector store in sync with the latest documentation.
- **Harness** — Tool parse/lint error retries (capped at 2) ensure that if a RAG search result is malformed, the system gracefully retries rather than cascading failures.

### Key Files

- `server.py` — Main FastAPI application (chunking, embedding, indexing, search)
- `deploy-orin-rag.yml` — Ansible playbook for systemd configuration and deployment
- `/opt/raphael-rag/cache` — Persistent model weight cache

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:27 AM EST.*
