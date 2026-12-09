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

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It intelligently keeps headings attached to their body text and handles oversized blocks by sliding-window splitting.

### Qdrant Vector Store

Qdrant runs locally on port **6333**. The collection `homelab_knowledge` uses 384-dimensional vectors with cosine distance. Each point stores the source, path, chunk index, a normalized content hash, and the raw text payload.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Copies `server.py` to the Orin Nano
2. Installs Python dependencies (FastAPI, FastEmbed, Qdrant client)
3. Configures a **systemd unit** (`raphael-rag.service`) to run the FastAPI app
4. Ensures the model cache directory exists at `/opt/raphael-rag/cache`

### Data Flow

```
Wiki/Docs → POST /index → chunk_markdown() → FastEmbed → Qdrant upsert
Query     → POST /search → FastEmbed (query prefix) → Qdrant query → ranked results
```

### Port & Connectivity

| Service | Port | Protocol |
|---------|------|----------|
| RAG API | 8000 (default) | HTTP |
| Qdrant | 6333 | HTTP |

The RAG server connects to Qdrant via `http://localhost:6333`—both run on the same Orin Nano node.

### Integration with Other Components

- **Orchestrator** calls `/search` to retrieve relevant runbooks before generating responses
- **Wiki tools** call `/index` to keep the vector store in sync with documentation changes
- The **TTS Adapter** (`tts_adapter_server.py`) also runs on Orin Nano but is a separate service for voice synthesis via GPT-SoVITS

### Key Design Decisions

- **Local embeddings** avoid network latency and GPU contention with the main LLM
- **Cosine distance** with BGE-small provides good retrieval quality at minimal compute cost
- **Per-document deduplication** via `_delete_doc_points()` ensures re-indexing doesn't create duplicates
- **Deterministic point IDs** (MD5 of source:path:index) enable idempotent upserts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:40 PM EST.*
