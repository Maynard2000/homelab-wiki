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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following block to preserve context.
- **Size-bounded packing**: Merged blocks are accumulated into chunks up to **900 characters** with a **140-character overlap** between consecutive chunks.
- **Oversized block splitting**: Any single block exceeding 900 characters is split into overlapping windows using a step of `size - overlap` (760 chars).

### Deduplication at Search Time

The `/search` endpoint over-fetches (`limit * 2`) from Qdrant, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages from crowding results when the same content appears in multiple indexed documents.

### Point Identity & Idempotent Indexing

Each point's ID is an MD5 hash of `"{source}:{path}:{chunk_index}"`, making it deterministic. Before upserting, the `/index` endpoint deletes any existing points for the same `source`/`path` pair (unless `reset` is true, which wipes the entire collection). This means re-indexing a document is safe and idempotent — no stale chunks accumulate.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading weights at runtime.

### Port & Network Topology

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Server** | `8002` | FastAPI HTTP API (inferred from wiki planner config) |
| **Qdrant** | `6333` | Local vector database (same host) |

The RAG server connects to Qdrant via `http://localhost:6333` — both run on the same Orin Nano node, so no cross-network latency is introduced.

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│  Orin Nano                                              │
│                                                         │
│  ┌──────────────┐    POST /index     ┌──────────────┐  │
│  │  sync_rag.py │ ──────────────────▶│  RAG Server  │  │
│  │  (lab-runner)│                    │  :8002       │  │
│  └──────────────┘                    └──────┬───────┘  │
│                                             │           │
│                                    embed    │  upsert   │
│                                    (FastEmbed)  query   │
│                                             │           │
│                                             ▼           │
│                                      ┌──────────────┐  │
│                                      │    Qdrant    │  │
│                                      │    :6333     │  │
│                                      └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

1. **Indexing**: The `sync_rag.py` tool (in `lab-runner/tools/`) sends documents to `POST /index`. The server chunks, embeds, and upserts into Qdrant.
2. **Querying**: Other Raphael components (wiki planner, lab-runner) send queries to `POST /search`. The server embeds the query, retrieves top-k vectors from Qdrant, deduplicates, and returns ranked passages.

### Integration with Wiki Planner

The `_wiki_planner.py` configuration confirms the RAG service is referenced with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"` and watches for changes in `sync_rag.py`, `rag`, and `qdrant` keywords. This means the wiki planner uses the RAG server to retrieve relevant documentation context when generating or updating wiki pages.

### Key Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Local model weight cache directory |

### Request/Response Models

| Endpoint | Request Body | Response |
|----------|-------------|----------|
| `GET /health` | — | `{status, node, model, points}` |
| `POST /index` | `{docs: [{source, path, text}], reset: bool}` | Upsert confirmation |
| `POST /search` | `{query: str, limit: int}` | `{results: [{score, source, path, text}]}` |

---

## Summary

The Raphael RAG Server is a lightweight, self-contained semantic search sidecar. It pairs FastEmbed's local embedding model with a co-located Qdrant instance to deliver fast, dependency-free retrieval over homelab documentation. The Ansible-managed deployment ensures reproducibility, and the idempotent indexing design means documentation can be re-synced at any time without manual cleanup.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:32 AM EST.*
