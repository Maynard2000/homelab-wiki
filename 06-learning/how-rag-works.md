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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere.

## 2. Configuration & Components

### Document Sources & Filtering

`sync_rag.py` collects files from three origins:

| Source | Location | Method |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` |
| `lab-runner` | `~/lab-runner` | Local `rglob` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

### Incremental Sync via Hash Cache

Each document's text is SHA-256 hashed (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Unchanged files** — hash matches → skipped entirely.
3. **Deleted files** — key present in previous cache but absent from current scan → stale points deleted from [Qdrant](/06-learning/how-rag-works).
4. **Full reset** (`--reset` flag) — collection is dropped and rebuilt from scratch.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses a paragraph-aware strategy:

- Splits on double newlines into blocks.
- Merges short blocks (<90 chars) or headings with the next block.
- Oversized blocks are split with a sliding window (`size - overlap` step).

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|---|---|
| Model | `BAAI/bge-small-en-v1.5` via FastEmbed |
| Vector dim | 384 |
| Distance | Cosine similarity |
| Collection | `homelab_knowledge` |
| Qdrant URL | `http://localhost:6333` |
| Cache path | `/opt/raphael-rag/cache` |

The BGE query prefix `"Represent this sentence for searching relevant passages: "` is prepended to search queries for asymmetric retrieval quality.

### Search Endpoint

`POST /search` accepts a `query` string and optional `limit` (default 5). It embeds the query, runs a cosine-similarity search against Qdrant, and returns the top-K chunks with their source/path metadata. The Raphael agent's `rag_search` tool (listed in `capability_gate.py` as a core grounding tool) calls this endpoint before composing answers.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Purpose |
|---|---|---|
| Qdrant | `6333` | Vector storage & search |
| FastAPI (`server.py`) | Configured via `RAG_URL` | `/index`, `/search`, `/health` |

### Systemd & Process Layout

`server.py` runs as a FastAPI application on `orin-nano`. The `ensure_collection()` function runs at startup, creating the `homelab_knowledge` collection if it doesn't exist. The embedder is initialized once at module load — no lazy loading.

### Sync Playbook

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG stack to `orin-nano`. It imports `QdrantClient`, `PointStruct`, and `VectorParams` for collection management.

### Running a Sync

```bash
# Incremental sync (only changed files)
python -m tools.sync_rag

# Full rebuild
python -m tools.sync_rag --reset
```

The `run()` function in `sync_rag.py` orchestrates the full pipeline: collect docs → compare hashes → POST changed docs to `/index` → POST deletions → update hash cache.

### Integration with Raphael

The `capability_gate.py` module ensures `rag_search` is always included in the matched tools list (it's in `CORE_GROUNDING_TOOLS`). This means every Raphael response is grounded by at least one RAG lookup, preventing hallucinations about infrastructure state.

### Health Check

```bash
curl http://orin-nano:<port>/health
# Returns: {"status":"ok","node":"orin-nano","model":"BAAI/bge-small-en-v1.5","points":<count>}
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt so answers are grounded in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU server. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dimensional vectors. |
| **Cosine Similarity** | A measure of how similar two vectors are (0 = unrelated, 1 = identical), used to rank search results. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes. |
| **FastAPI** | A modern Python web framework used to serve the RAG search/index API. |
| **Sidecar** | A helper process running alongside the main service, providing a supporting capability (here, knowledge retrieval). |
| **Top-K** | The number of most

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:29 PM EST.*
