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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. Model weights are cached at `/opt/raphael-rag/cache` so they survive restarts without re-downloading.

### Chunking Strategy

Documents are split using a `chunk_markdown` function with **900-character** chunks and **140-character** overlap. The chunker is Markdown-aware: it merges short blocks, keeps headings attached to their content, and handles oversized blocks with a sliding window.

### Vector Store (Qdrant)

A local Qdrant instance at `localhost:6333` stores embeddings in the `homelab_knowledge` collection (384-dimensional, cosine distance). Each point carries a payload with `source`, `path`, `chunk` index, a normalized content hash, and the raw text. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Writes `server.py` to the Orin Nano node.
2. Configures a **systemd unit** (`raphael-rag`) to run the FastAPI app.
3. Ensures the model cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

```
Wiki/Docs ──► POST /index ──► chunk_markdown() ──► FastEmbed ──► Qdrant upsert
                                                                      │
Raphael Tool ──► POST /search ──► FastEmbed (query) ──► Qdrant query ──► ranked results
```

1. **Indexing:** A caller (e.g., wiki planner or `wiki_write` hook) sends documents to `POST /index`. The server chunks, embeds, and upserts each chunk into Qdrant. Before upserting, it deletes any existing points for the same `source`/`path` pair to avoid stale duplicates.
2. **Retrieval:** Raphael's `wiki_search` tool sends a query to `POST /search`. The query is prefixed with the BGE search instruction string, embedded, and matched against Qdrant. The top-k results (default 5) are returned with scores and source metadata.

### Key Design Decisions

- **Stateless server, stateful Qdrant:** The FastAPI app holds no persistent state; all vectors live in Qdrant. Restarting the service is safe—`ensure_collection()` recreates the collection if missing.
- **Deterministic IDs:** MD5-based point IDs mean re-indexing the same document overwrites rather than duplicates.
- **Local embeddings:** Running FastEmbed on-node avoids network hops and keeps the RAG pipeline self-contained on the Orin Nano.

### Related Services on Orin Nano

The Orin Nano also hosts a **GPT-SoVITS TTS adapter** (`tts_adapter_server.py`) providing voice synthesis via `/v1/audio/speech`. This is a separate service with its own systemd unit and does not share infrastructure with the RAG server beyond the physical node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:06 PM EST.*
