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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server needed. Model weights are cached at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Each document chunk is prefixed with its `[source/path]` tag before embedding, giving the model structural context.

### Markdown Chunking (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The chunker is heading-aware: it merges short blocks, keeps headings attached to their body text, and applies sliding-window splitting for oversized blocks. This ensures no semantic section is lost at chunk boundaries.

### Deduplication & Upsert Logic

Before indexing, each chunk is hashed (SHA-256 of whitespace-normalized text, truncated to 16 chars). On re-index, existing points for the same `source`/`path` are deleted via a Qdrant filter before new points are upserted—preventing stale duplicates.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned by the Ansible playbook **`deploy-orin-rag.yml`**, which:

1. Writes `server.py` to the target node
2. Configures a **systemd unit** (`raphael-rag.service`) to run the FastAPI app via uvicorn
3. Ensures the model cache directory exists at `/opt/raphael-rag/cache`

### Network & Ports

| Service | Endpoint |
|---------|----------|
| RAG API | `localhost:8000` (uvicorn) |
| Qdrant | `localhost:6333` |

Both run on the same node—no cross-network latency.

### Data Flow

1. **Indexing:** A caller (e.g., wiki planner) POSTs documents to `/index`. The server chunks → embeds → upserts into Qdrant.
2. **Retrieval:** A caller POSTs a query to `/search`. The server embeds the query → hits Qdrant → returns ranked results.
3. **Health:** Monitoring tools poll `/health` for point counts and status.

### Sibling Service on Orin Nano

The same node also hosts the **TTS Adapter** (`tts_adapter_server.py`), a FastAPI sidecar for GPT-SoVITS voice synthesis. It proxies to a backend at `127.0.0.1:9880`, manages voice profiles from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`, and exposes `/v1/audio/speech` for text-to-speech requests. This is a separate service from the RAG server but shares the Orin Nano node.

---

## Key Design Decisions

- **Local embeddings, no GPU server** — FastEmbed runs the BGE model in-process, keeping the stack lightweight.
- **Single Qdrant collection** — All homelab knowledge lives in one `homelab_knowledge` collection with cosine similarity, simplifying queries.
- **Idempotent re-indexing** — The delete-then-upsert pattern means callers can safely re-index without manual cleanup.
- **BGE query prefix** — Queries are prefixed with the standard BGE retrieval instruction, improving recall over raw queries.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:09 AM EST.*
