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

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. It produces 384-dimensional vectors. The model cache is pinned to `/opt/raphael-rag/cache` via the `FASTEMBED_CACHE_PATH` environment variable so weights persist across restarts without re-downloading.

### Chunking Strategy

The `chunk_markdown()` function splits documents at paragraph boundaries (double newlines), merging short blocks and headings with their following content. Chunks target ~900 characters with 140-character overlap. Oversized blocks are split with a sliding window. Each chunk is prefixed with `[source/path]` context before embedding to improve retrieval relevance.

### Deduplication & Idempotent Indexing

Before upserting, the server deletes any existing points matching the same `source` + `path` pair (via a Qdrant filter). Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, so re-indexing the same document overwrites rather than duplicates.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned by the Ansible playbook **`deploy-orin-rag.yml`** in the `homelab-iac` repository. The playbook writes `server.py` to the Orin Nano, configures a **systemd unit** (`raphael-rag.service`), and ensures the Qdrant instance is reachable at `localhost:6333`.

### Data Flow

```
Wiki/Docs ──► POST /index ──► chunk_markdown()
                                    │
                                    ▼
                            FastEmbed (bge-small)
                                    │
                                    ▼
                            Qdrant upsert (384-dim)
                                    │
                                    ▼
Raphael Tool ──► POST /search ──► embed query ──► Qdrant query_points
                                                        │
                                                        ▼
                                                Ranked passages + scores
```

### Key Ports & Endpoints

- **Qdrant:** `localhost:6333` (HTTP REST)
- **RAG Server:** FastAPI default (typically `8000`), managed by systemd

### Integration with Other Services

The RAG server is a **sidecar**—it does not run the LLM itself. Instead, Raphael's orchestrator calls `/search` to retrieve relevant documentation chunks, then injects those passages into the LLM prompt as context. This keeps the context window small while providing accurate, up-to-date homelab knowledge.

The upgrade plan (documented in `semantic-vector-rag.md`) envisions embedding serving on **`z170n` (`192.168.1.103`)** and vector storage on **`sandbox` (`192.168.1.99`)** using sqlite-vec for a fully stateless ai-master architecture. However, the current production deployment runs entirely on the Orin Nano with Qdrant as the vector store.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:33 PM EST.*
