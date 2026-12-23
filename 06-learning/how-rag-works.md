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
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH into wiki host, collect `.md` | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text.
2. Compares against the previous run's cache.
3. Only sends **changed or new** documents to the server's `/index` endpoint.
4. Detects **deleted** documents (keys present in old cache but absent from current scan) and removes their vectors.

This makes periodic re-indexing fast — only diffs are processed.

### Server-Side Chunking & Embedding

`server.py` runs as a FastAPI app on `orin-nano`. Its `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It intelligently merges short blocks and headings with their following content to preserve context.

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The model cache lives at `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time for better retrieval quality.

### Vector Storage

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge`. Each point stores:

- **Vector**: 384-dim embedding
- **Payload**: `source`, `path`, `chunk` index, `hash`, and the raw `text`

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

### Integration with Raphael Agent

The `capability_gate.py` module lists `rag_search` as a **core grounding tool** — it's always included in the matched tool set regardless of user intent. This ensures every Raphael response is grounded in retrieved context rather than relying solely on model weights.

## 3. Deployment & Wiring

### Ports & Endpoints

| Component | Port | Role |
|-----------|------|------|
| Qdrant | `6333` | Vector store (HTTP API) |
| `server.py` (FastAPI) | Configured via `RAG_URL` | Index & search API |

The server exposes three endpoints:

- **`GET /health`** — Returns status, model name, and point count.
- **`POST /index`** — Accepts a batch of `DocItem` objects (source, path, text). Optionally accepts `reset: true` to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit (default 5). Returns top-K chunks by cosine similarity.

### Sync Client Configuration

The sync client reads its target from `config.py`:

- `RAG_URL` — Base URL of the FastAPI server on `orin-nano`.
- `WIKI_HOST` — SSH hostname/IP of the OtterWiki instance.

The `_rag_node_label()` helper resolves the RAG URL's hostname against `lab-runner/inventory.json` to produce a human-readable node label for logging.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano`, listening on port 6333.
2. **`server.py`** is deployed to `orin-nano` with FastEmbed cache pre-populated at `/opt/raphael-rag/cache`. It auto-creates the `homelab_knowledge` collection on startup if it doesn't exist.
3. **`sync_rag.py`** runs from the control node (where `homelab-iac` and `lab-runner` repos live). It can be invoked manually or via the Raphael agent's tool system.
4. **Periodic re-indexing** is handled by the "periodic review" process, which calls `sync_rag.run()` to pick up any changed files since the last sync.

### Reset vs. Incremental

- **Incremental** (default): Only changed/new docs are indexed; deleted docs are removed. Fast, suitable for routine syncs.
- **Reset** (`reset=True`): Drops the entire collection and re-indexes everything. Use when the embedding model changes or the collection schema needs rebuilding.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an LLM response, grounding answers in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Cosine Similarity** | A measure of how similar two vectors are (0 to 1), used here to rank retrieved chunks by relevance. |
| **FastAPI** | A modern Python web framework used to build the RAG server's HTTP API. |
| **SHA-256** | A cryptographic hash function used to detect file changes between sync runs. |
| **Sidecar** | An architectural pattern where a helper service runs alongside the main application

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:03 PM EST.*
