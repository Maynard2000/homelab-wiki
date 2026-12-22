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

### Document Sources & Collection

`sync_rag.py` gathers documents from three origins:

| Source | Method | Filter |
|--------|--------|--------|
| `homelab-iac` | Local `rglob` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local `rglob` | Same allowed extensions |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` only |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key present in previous hashes but absent from current collection → deleted from Qdrant via `_delete_doc_points()`.
3. **Unchanged files** — hash matches → skipped entirely.

A `reset=True` flag wipes the entire collection and re-indexes everything from scratch.

### Server-Side Chunking (`chunk_markdown`)

The server splits documents into chunks of **900 characters** with **140-character overlap**. The algorithm:

- Splits on double newlines into blocks.
- Merges short blocks (<90 chars) and heading blocks with the next block.
- Packs blocks into chunks up to 900 chars.
- Oversized blocks are split with a sliding window (step = 760 chars).

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Cache path | `/opt/raphael-rag/cache` |
| Vector DB | Qdrant on `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |

The [BGE](/06-learning/how-rag-works) model is lightweight enough for edge deployment on the Orin Nano while providing strong semantic retrieval quality.

### Point Structure

Each indexed chunk becomes a Qdrant `PointStruct` with:

- **ID**: MD5 of `source:path:chunk_index`
- **Vector**: 384-dim embedding
- **Payload**: `source`, `path`, `chunk` (index), `hash` (normalized text hash), `text` (raw chunk)

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert documents (or full reset) |
| `/search` | POST | Query top-K chunks by cosine similarity |

The server listens on `orin-nano` and is accessed via `RAG_URL` (configured in `config.py`). Qdrant itself binds to `localhost:6333` — it is never exposed externally.

### Capability Gate Integration

RAG search is registered as a **core grounding tool** in `capability_gate.py`. The constant `CORE_GROUNDING_TOOLS` includes `"rag_search"`, meaning it is always injected into the matched tool set regardless of user intent. This guarantees the LLM can retrieve grounded context on every turn without explicit user invocation.

### Sync Invocation

`sync_rag.py` exposes a `run(reset=False)` function. It:

1. Collects all documents from the three sources.
2. Compares hashes against the cache.
3. POSTs changed documents to `RAG_URL/index`.
4. POSTs deletions for stale entries.
5. Writes the new hash cache to disk.

The tool is registered with `TOOL_NAME = "sync_rag"` and described as rebuilding or incrementally updating the Qdrant index. It can be triggered manually or via scheduled playbooks (e.g., `migrate-tier0-to-orin-nano.yml` handles initial Qdrant setup with `VectorParams` and `PointStruct` imports).

### Operational Notes

- The FastEmbed cache path is set via environment variable `FASTEMBED_CACHE_PATH` before the model loads.
- The server calls `ensure_collection()` at startup, creating the collection if it doesn't exist.
- On `/index` without reset, existing points for a given `source`+`path` are deleted before upserting new chunks — preventing stale duplicates.
- The search endpoint applies the BGE query prefix automatically before embedding the user's query string.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM to answer, grounding its response in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs fast similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy GPU dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dimensional vectors. |
| **Cosine Similarity** | A measure (0 to 1) of how similar two vectors are based on the angle between them; used to rank retrieved chunks by relevance. |
| **Chunk** | A segment of a document (here ~900 chars) that is embedded and stored individually for retrieval. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:06 PM EST.*
