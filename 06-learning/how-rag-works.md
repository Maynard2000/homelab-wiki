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

| Source | Method | Path |
|--------|--------|------|
| `homelab-iac` | Local rglob | `~/homelab-iac` |
| `lab-runner` | Local rglob | `~/lab-runner` |
| `otterwiki` | SSH to wiki host | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of every document's text.
2. Compares against the previous cache — only changed or new docs are sent to the server.
3. Detects **stale keys** (files deleted since last sync) and issues targeted deletes.
4. Writes the new hash cache for the next run.

A `reset=True` flag forces a full re-index, wiping the Qdrant collection first.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses a paragraph-aware strategy:

- Splits on double newlines into blocks.
- Merges short blocks (<90 chars) or heading blocks with the next block.
- Oversized blocks are split with sliding-window overlap.

Each chunk is prefixed with `[source/path]` metadata before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Embedder | FastEmbed (CPU-optimized ONNX) |
| Cache path | `/opt/raphael-rag/cache` |
| Vector DB | Qdrant on `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |

The BGE model uses a query prefix (`"Represent this sentence for searching relevant passages: "`) at search time to improve retrieval quality for asymmetric query-document pairs.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + upsert) |
| `/search` | POST | Cosine similarity search, top-K |

The `/index` endpoint deletes existing points for a given `source`+`path` before upserting new chunks, preventing duplicates on re-sync.

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant** listens on `localhost:6333` (gRPC + REST) on `orin-nano`.
- **FastAPI server** (`server.py`) binds to a port on `orin-nano`, reachable by the control node via `RAG_URL` (configured in `config.py`).
- The control node's `sync_rag.py` resolves the RAG node label by cross-referencing `RAG_URL` against `lab-runner/inventory.json`.

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` provisions Qdrant on `orin-nano`, importing `QdrantClient`, `PointStruct`, and `VectorParams` for collection setup. The FastEmbed cache is pre-populated at `/opt/raphael-rag/cache` to avoid downloading the model at runtime.

### Raphael Agent Integration

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means **every prompt** automatically includes `rag_search` in the matched tools list, ensuring the agent always has access to grounded knowledge retrieval regardless of what the user asks. The gate scores tools by stem-matching against the registry description, but core grounding tools are unconditionally appended.

### Operational Flow

1. **Initial setup:** Run `sync_rag.py --reset` to build the full index from scratch.
2. **Periodic updates:** Cron or manual invocation of `sync_rag.py` (no `--reset`) performs incremental sync — only changed files are re-embedded.
3. **Query time:** The Raphael agent calls `POST /search` with the user's question, receives top-K chunks with source attribution, and injects them into the LLM context window.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a pattern that retrieves relevant documents before generating an answer, grounding the LLM in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **FastEmbed** | A lightweight Python library for generating text embeddings using ONNX-optimized models on CPU. |
| **BGE** | BAAI General Embeddings — a family of embedding models from Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dimensional vectors. |
| **Cosine Similarity** | A metric measuring the angle between two vectors; 1.0 = identical, 0.0 = unrelated. Used here to rank chunk relevance. |
| **Top-K** | The number of most-relevant results returned from a vector search (default 5 in this system). |
| **Chunk** | A segment of a document (here ~900 chars) stored as a single vector; the atomic unit of retrieval. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:20 PM EST.*
