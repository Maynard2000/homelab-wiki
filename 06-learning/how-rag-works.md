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

| Source | Location | Method |
|--------|----------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem walk |
| `lab-runner` | `~/lab-runner` | Local filesystem walk |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are also excluded. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync via Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of every document's text.
2. Compares against the previous run's cache.
3. Only sends **changed or new** documents to the server.
4. Detects **deleted** files (keys present in old cache but absent from current scan) and removes their vectors from [Qdrant](/06-learning/how-rag-works).

A `--reset` flag forces a full rebuild, wiping the collection and re-indexing everything.

### Server-Side Chunking (`chunk_markdown`)

The FastAPI server (`server.py`) receives documents and splits them into chunks using a paragraph-aware strategy:

- **Chunk size:** 900 characters (default).
- **Overlap:** 140 characters between consecutive chunks of oversized blocks.
- **Block merging:** Short blocks (<90 chars), headings, and horizontal rules are merged with the following block to preserve context.

Each chunk is embedded with the `BAAI/bge-small-en-v1.5` model via FastEmbed, producing a 384-dimensional vector. The embedding input is prefixed with `[source/path]` for provenance. A BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is applied at search time for asymmetric retrieval.

### Qdrant Collection

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |
| Point ID | MD5 of `source:path:chunk_index` |
| Payload fields | `source`, `path`, `chunk`, `hash`, `text` |

The collection is auto-created on server startup if it doesn't exist.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K chunks |

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant** listens on `localhost:6333` on `orin-nano` (not exposed externally).
- **FastAPI server** binds to a port on `orin-nano` (configured via `RAG_URL` in `config.py`).
- The control node reaches the server over the lab network using the URL stored in `RAG_URL`.

### FastEmbed Cache

The embedding model cache is pinned to `/opt/raphael-rag/cache` via the `FASTEMBED_CACHE_PATH` environment variable, ensuring the model is pre-downloaded and doesn't fetch from Hugging Face at runtime.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means **every user query** automatically includes a RAG search step — the agent retrieves relevant chunks before composing its answer. This is non-negotiable grounding: the agent cannot answer without consulting the vector store.

### Playbook Deployment

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG server to `orin-nano`, including Python dependencies (`qdrant-client`, `fastembed`) and environment setup.

### Operational Commands

| Action | Command |
|--------|---------|
| Full re-index | `sync_rag.run(reset=True)` |
| Incremental sync | `sync_rag.run()` |
| Health check | `GET /health` on RAG URL |
| Manual search | `POST /search` with `{"query": "...", "limit": 5}` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BAAI/bge-small-en-v1.5** | A specific 384-dimension embedding model optimized for English passage retrieval. |
| **Cosine similarity** | A measure of vector similarity (0–1) based on the angle between two vectors; used to rank retrieved chunks. |
| **SHA-256** | A cryptographic hash function used here to detect file changes between sync runs. |
| **FastAPI** | A modern Python web framework used to serve the RAG search/index API. |
| **Sidecar** | An auxiliary service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **Upsert** | A database operation that inserts a new record or updates an existing one. |
| **Top-K** | The number of most-similar results returned from a vector search. |
| **Payload** | Metadata

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:15 AM EST.*
