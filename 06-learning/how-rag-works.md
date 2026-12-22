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
| `homelab-iac` | Local filesystem | `~/homelab-iac` |
| `lab-runner` | Local filesystem | `~/lab-runner` |
| `otterwiki` | SSH to wiki host | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

Each document's content is hashed with SHA-256 (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash changed are re-indexed. Stale documents (keys present in the old cache but absent from the current scan) are deleted from Qdrant. A `--reset` flag forces a full rebuild.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses a paragraph-aware strategy:

1. Split on double-newline boundaries
2. Merge short blocks (<90 chars) and headings with their successors
3. Pack blocks into chunks up to `size` (900 chars)
4. For oversized blocks, slide a window with `step = size - overlap`

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The embedding input is prefixed with `[source/path]` for context. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time per BGE best practices.

### Qdrant Collection

The collection `homelab_knowledge` stores points with this payload schema:

| Field | Purpose |
|-------|---------|
| `source` | Origin repo name |
| `path` | Relative file path |
| `chunk` | Chunk index within file |
| `hash` | Normalized content hash |
| `text` | Raw chunk text |

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |

The `/search` endpoint accepts a `query` string and `limit` (default 5), returns the top-K chunks ranked by cosine similarity.

## 3. Deployment & Wiring

### Ports & Network

- **Qdrant**: `localhost:6333` on `orin-nano` (not exposed externally)
- **FastAPI server**: Runs on `orin-nano`, accessible via `RAG_URL` (configured in `config.py`)
- **SSH**: Wiki documents are pulled via SSH to `WIKI_HOST` with a 12-second timeout

### FastEmbed Cache

The environment variable `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache` on `orin-nano`, ensuring the model weights are cached locally and not re-downloaded on restart.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every prompt automatically includes `rag_search` in the matched tools list, ensuring the agent always has access to the knowledge base without explicit user invocation. The gate scores available tools by stem-matching against the tool registry, but core grounding tools are unconditionally appended.

### Sync Invocation

`sync_rag.py` exposes a `run(reset=False)` function. It:
1. Collects all documents from the three sources
2. Compares hashes against the cache
3. POSTs changed documents to `{RAG_URL}/index`
4. POSTs deletions for stale documents
5. Writes the updated hash cache

The sync can be triggered manually or via the Raphael tool system (registered as `sync_rag` with description "Rebuild or incrementally update the Qdrant RAG index").

### Node Labeling

The `_rag_node_label()` helper resolves the RAG host's IP to a human-readable hostname by cross-referencing `~/lab-runner/inventory.json`, providing clear attribution in logs and responses.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models by Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors |
| **Qdrant** | An open-source vector database optimized for similarity search |
| **Cosine similarity** | A measure of vector similarity (0–1) based on the angle between two vectors; used to rank search results |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection |
| **MD5** | A 128-bit hash function; used here only for generating deterministic point IDs (not for security) |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints |
| **Upsert** | Update or insert — a database operation that creates a record if it doesn't exist,

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:30 AM EST.*
