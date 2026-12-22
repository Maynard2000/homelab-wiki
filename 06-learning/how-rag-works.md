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
| `otterwiki` | SSH + remote Python | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

All collected text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each sync run:

1. Documents whose hash changed are queued for indexing.
2. Documents whose hash is unchanged are skipped.
3. Documents that previously existed but are now gone are deleted from [Qdrant](/06-learning/how-rag-works) via filtered point deletion.
4. A `--reset` flag wipes the entire collection and re-indexes everything.

### Embedding Model

The server uses **BAAI/bge-small-en-v1.5** via the FastEmbed library. This produces 384-dimensional vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for better retrieval quality — a BGE-specific convention.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It's markdown-aware:

- Splits on double-newline paragraph boundaries.
- Merges short blocks (<90 chars) and headings with their following content.
- For blocks exceeding the chunk size, applies a sliding window with the configured overlap.

Each chunk is prefixed with `[source/path]` metadata before embedding, giving the vector semantic context about its origin.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` and uses cosine distance. Each point stores:

- **id**: MD5 of `source:path:chunk_index`
- **vector**: 384-dim embedding
- **payload**: `source`, `path`, `chunk` index, `hash`, and raw `text`

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset documents |
| `/search` | POST | Query top-K chunks by similarity |

The server is a FastAPI app titled "Raphael RAG Sidecar (Orin Nano)". The `RAG_URL` config variable on the control node points to this service.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects all documents from the three sources.
2. Compares hashes against the cache.
3. POSTs changed documents to `/index` on the RAG server.
4. Updates the local hash cache.
5. Deletes stale entries for removed files.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically includes `rag_search` in the matched tools list, ensuring the agent always has access to retrieved context before generating a response. The agent calls the `/search` endpoint with the user's query, receives the top-K most relevant chunks, and injects them into the LLM prompt as grounding context.

### Qdrant Setup

The `ensure_collection()` function runs at server startup. If the `homelab_knowledge` collection doesn't exist, it creates it with `VectorParams(size=384, distance=Distance.COSINE)`. The migration playbook (`migrate-tier0-to-orin-nano.yml`) handles Qdrant deployment on the Orin Nano using the `qdrant-client` Python library with `PointStruct` and `VectorParams`.

### FastEmbed Cache

The environment variable `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache`, ensuring the embedding model weights are cached persistently on the Orin Nano rather than re-downloaded on each restart.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors; lower distance = more similar. |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints. |
| **SHA-256** | A cryptographic hash function used to detect file changes between sync runs. |
| **Top-K** | The number of most-similar results returned from a vector search. |
| **Sidecar** | An auxiliary service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI, optimized for retrieval tasks. |
| **Payload** | In Qdrant, the metadata stored alongside each vector (source, path, text, etc.). |
| **Upsert**

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:26 AM EST.*
