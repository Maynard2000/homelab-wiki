# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation ([RAG](/06-learning/how-rag-works)) solves a fundamental [LLM](/06-learning/how-rag-works) limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

In this homelab, the RAG system serves as a **knowledge sidecar** running on `orin-nano`. It indexes three document sources — `homelab-iac`, `lab-runner`, and `OtterWiki` — into a Qdrant vector database, then exposes a search API that the Raphael agent queries before answering questions.

### High-Level Data Flow

```
Documents (repos + wiki)
        │
        ▼
  sync_rag.py ──► chunk & hash ──► POST /index
        │                              │
        │                        server.py (FastAPI)
        │                              │
        │                     chunk_markdown()
        │                              │
        │                     FastEmbed (BAAI/bge-small-en-v1.5)
        │                              │
        │                     Qdrant (localhost:6333)
        │
  User Query ──► POST /search ──► cosine similarity
        │                              │
        ▼                              ▼
  Top-K chunks injected into LLM prompt
```

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere on the network.

## 2. Configuration & Components

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Method | Location |
|--------|--------|----------|
| `homelab-iac` | Local filesystem walk | `~/homelab-iac` |
| `lab-runner` | Local filesystem walk | `~/lab-runner` |
| `otterwiki` | SSH to wiki host, glob `*.md` | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

Each document is SHA-256 hashed (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key exists in previous hashes but not in current collection → deleted from Qdrant via `_delete_doc_points()`.
3. **Unchanged files** — hash matches → skipped entirely.

A `--reset` flag forces a full rebuild (collection deleted and recreated).

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph-boundary splitting (`\n{2,}`), then merges short blocks (<90 chars) or headings with their successors. Oversized blocks are split with the configured step size.

Each chunk is embedded using **FastEmbed** with model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The embed input is prefixed with `[source/path]` metadata and a BGE query prefix for search-time queries.

### Qdrant Collection Schema

| Field | Type | Purpose |
|-------|------|---------|
| `id` | MD5 hash | Unique point ID per chunk |
| `vector` | float[384] | Embedding vector |
| `source` | string | Origin repo name |
| `path` | string | Relative file path |
| `chunk` | int | Chunk index within doc |
| `hash` | string | Normalized content hash |
| `text` | string | Raw chunk text |

Collection name: `homelab_knowledge`. Created automatically on server start if missing.

### Search Endpoint

`POST /search` accepts a `query` string and optional `limit` (default 5). The query is embedded with the BGE search prefix, then a cosine similarity search returns the top-K chunks. These are injected into the LLM prompt as grounding context.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Protocol |
|----------|------|----------|
| `server.py` (FastAPI) | 8000 | HTTP |
| Qdrant | 6333 | HTTP (localhost) |

The FastAPI server binds on `orin-nano` and exposes `/health`, `/index`, and `/search`. Qdrant runs locally on the same device at `localhost:6333`.

### Environment & Paths

- **FastEmbed cache:** `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var)
- **Hash cache (client):** `~/.cache/raphael_rag_hashes.json`
- **Wiki repo (remote):** `/opt/otterwiki/app-data/repository`

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically includes RAG search results in the agent's context — no explicit tool invocation needed. The gate ensures the LLM always has grounded knowledge before responding.

### Sync Invocation

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It reads `RAG_URL` and `WIKI_HOST` from `config.py`, resolves the node label from `lab-runner/inventory.json`, and POSTs documents to the server's `/index` endpoint. The tool description confirms its scope: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Operational Notes

- The server calls `ensure_collection()` at startup — no manual collection creation needed.
- Upserts use `qdrant.upsert()` which handles both insert and update atomically.
- Deletion uses `FilterSelector` matching on `source` + `path` fields to remove stale points before re-indexing a changed file.
- The two-process design means you can trigger syncs from the control node without SSH-ing into `orin-nano`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models (`BAAI/bge-small-en-v1.5` used here, 384 dimensions). |
| **Cosine Similarity** | A metric measuring how similar two vectors are (0–1 scale); used to rank retrieved chunks by relevance. |
| **FastAPI** | A modern Python web framework used to serve the RAG search/index API endpoints. |
| **Sidecar**

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:52 AM EST.*
