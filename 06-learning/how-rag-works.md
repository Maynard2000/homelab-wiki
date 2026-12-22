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

`sync_rag.py` collects files from three origins:

| Source | Location | Method |
|--------|----------|--------|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` |
| `lab-runner` | `~/lab-runner` | Local `rglob` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

### Incremental Sync via Hash Cache

Each document's text is SHA-256 hashed (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key exists in previous hashes but not in current collection → deleted from Qdrant via `_delete_doc_points`.
3. **Unchanged files** — hash matches → skipped entirely.

A `reset=True` flag forces a full rebuild (collection deleted and recreated).

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Embedder | FastEmbed, cache at `/opt/raphael-rag/cache` |
| Vector DB | Qdrant on `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |

### Chunking Strategy

`chunk_markdown()` splits documents into ~900-character chunks with 140-character overlap. It respects Markdown structure by:

- Splitting on double-newline boundaries first.
- Merging short blocks (<90 chars) or heading blocks with the next block.
- Sliding-window splitting for blocks exceeding the size limit.

Each chunk is embedded with a source prefix: `[{source}/{path}]\n{chunk_text}`, giving the model provenance context.

### Server API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K |

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant** listens on `localhost:6333` (gRPC/HTTP) on `orin-nano`.
- **FastAPI server** (`server.py`) exposes the RAG API — the control node reaches it via `RAG_URL` (configured in `config.py`).
- **Wiki sync** uses SSH to `WIKI_HOST` with a 12-second timeout.

### Process Layout on `orin-nano`

1. **Qdrant** runs as a standalone service (Docker or native), persisting to `qdrant_storage/`.
2. **server.py** runs as a FastAPI app (uvicorn), loading the FastEmbed model at startup. The model cache is pre-populated at `/opt/raphael-rag/cache` to avoid downloading on boot.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects all documents from the three sources.
2. Compares hashes against the local cache.
3. POSTs changed/new docs to `{RAG_URL}/index`.
4. POSTs deletions for stale entries.
5. Writes the updated hash cache.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in `CORE_GROUNDING_TOOLS`, meaning it's **always available** to the agent regardless of prompt content. This ensures every conversation has the option to ground answers in indexed knowledge without requiring explicit tool invocation.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG server to `orin-nano`, importing `PointStruct`, `VectorParams`, and setting `FASTEMBED_CACHE_PATH` as environment variables.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM a question, so the answer is grounded in real data rather than just training memory. |
| **LLM** | Large Language Model — the AI (like GPT or Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure; used for smarter chunking of code files. |
| **FastEmbed** | A lightweight Python library for generating text embeddings quickly, used here to convert text chunks into vectors. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **Cosine Similarity** | A measure (0 to 1) of how similar two vectors are by comparing the angle between them. |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints. |
| **SHA-256** | A cryptographic hash function; here used to detect whether a file has changed since last sync. |
| **Top-K** | The number of most-similar results returned from a vector search (default 5 here). |
| **Sidecar** | A secondary service running alongside the main application, providing a supporting function (here, knowledge retrieval). |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **Overlap** | When chunking, repeating the last N characters of one chunk at the start of the next, so context isn't lost at

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:31 AM EST.*
