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

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text.
2. Compares against the previous cache — only changed or new documents are sent to the server.
3. Detects stale keys (files deleted or renamed) and issues targeted deletes.
4. Supports a `--reset` flag for full reindex from scratch.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph-aware splitting: headings and short blocks are merged with the following block to preserve context. Oversized blocks are split with a sliding window.

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The embed input is prefixed with `[source/path]` metadata so the model has document context during embedding. A BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is applied at search time for asymmetric retrieval.

### Qdrant Collection

The collection `homelab_knowledge` stores points with this payload schema:

| Field | Purpose |
|-------|---------|
| `source` | Origin repo name |
| `path` | Relative file path |
| `chunk` | Chunk index within file |
| `hash` | Normalized whitespace hash |
| `text` | Raw chunk content |

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + reindex) |
| `/search` | POST | Cosine similarity search, top-K |

## 3. Deployment & Wiring

### Ports & Services

- **Qdrant** listens on `localhost:6333` on `orin-nano` (not exposed externally).
- **FastAPI server** (`server.py`) runs on `orin-nano`, accessible via `RAG_URL` configured in `config.py`.
- The control node's `sync_rag.py` resolves the RAG host from `RAG_URL` and cross-references `lab-runner/inventory.json` for human-readable node labels.

### FastEmbed Cache

The environment variable `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache` on `orin-nano`, ensuring the embedding model is cached locally and doesn't re-download on restart.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically triggers a RAG search — the retrieved chunks are injected into the LLM prompt as grounding context before the agent responds. This is non-negotiable: RAG is always-on, not opt-in.

### Playbook Deployment

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG server to `orin-nano`, including collection of `qdrant_client` dependencies and environment setup.

### Operational Notes

- Run `sync_rag.py` after any repo change or wiki edit to keep the index fresh.
- Use `reset=True` only when the embedding model changes or the collection schema is modified.
- The health endpoint provides a quick sanity check: if `points` count drops unexpectedly, a sync may have failed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models from Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors. |
| **Cosine Similarity** | A distance metric measuring the angle between two vectors; values close to 1 mean high semantic similarity. |
| **Top-K** | The number of most-relevant results returned from a vector search. |
| **Upsert** | Update or insert — if a point ID exists, it's updated; otherwise it's created. |
| **Sidecar** | A secondary process running alongside the main application, providing supplementary capability (here, knowledge retrieval). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection. |
| **Payload** | In Qdrant, the metadata stored alongside a vector — here it includes source, path, chunk index, and raw text. |
| **Overlap** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:49 PM EST.*
