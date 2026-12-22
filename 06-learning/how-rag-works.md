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

| Source | Method | Path |
|--------|--------|------|
| `homelab-iac` | Local filesystem walk | `~/homelab-iac` |
| `lab-runner` | Local filesystem walk | `~/lab-runner` |
| `otterwiki` | SSH + remote Python | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Each document's content is hashed (first 16 hex chars). On subsequent runs:

- **New or changed files** → queued for indexing
- **Unchanged files** → skipped entirely
- **Deleted files** → stale keys detected and removed from Qdrant via `_delete_doc_points()`

A `--reset` flag forces a full rebuild, dropping the collection and re-indexing everything.

### Server-Side Chunking (`chunk_markdown`)

The FastAPI server (`server.py`) performs the actual chunking before embedding:

- **Block splitting**: Splits on double newlines (`\n{2,}`)
- **Header merging**: Short blocks (<90 chars) or headers are merged with the next block
- **Size target**: 900 characters per chunk with 140-character overlap
- **Oversized blocks**: Sliding window with step = `size - overlap`

Each chunk is prefixed with `[source/path]` metadata before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` via FastEmbed |
| Dimensions | 384 |
| Distance | Cosine similarity |
| Collection | `homelab_knowledge` |
| Cache path | `/opt/raphael-rag/cache` |

The BGE query prefix `"Represent this sentence for searching relevant passages: "` is applied at query time to align with the model's asymmetric retrieval training.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + rebuild) |
| `/search` | POST | Cosine similarity search, returns top-K |

### Integration with Raphael's Capability Gate

The `capability_gate.py` module ensures `rag_search` is always included in the matched tools list for every prompt. It's part of `CORE_GROUNDING_TOOLS` — the set of tools that are unconditionally available so the agent never answers without grounding.

## 3. Deployment & Wiring

### Ports & Network

- **Qdrant**: `localhost:6333` on `orin-nano` (not exposed externally)
- **RAG server**: FastAPI on `orin-nano`, accessed via `RAG_URL` config variable
- **Wiki SSH**: `sync_rag.py` SSHes to `WIKI_HOST` to pull OtterWiki markdown

### Process Layout

| Host | Process | Role |
|------|---------|------|
| Control node | `sync_rag.py` | Collects, hashes, POSTs to server |
| `orin-nano` | `server.py` | Embeds, stores, serves search |
| `orin-nano` | Qdrant | Vector storage engine |

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deployment of Qdrant and the RAG sidecar to `orin-nano`. It imports `QdrantClient`, `PointStruct`, and `VectorParams` from the `qdrant_client` library and sets `FASTEMBED_CACHE_PATH` for the embedding model cache.

### Typical Sync Invocation

```bash
python -m tools.sync_rag          # incremental update
python -m tools.sync_rag --reset  # full rebuild
```

The sync tool is registered in the Raphael tool registry under `TOOL_NAME = "sync_rag"` with a description indicating it rebuilds or incrementally updates the Qdrant index from all three sources.

### Node Label Resolution

`_rag_node_label()` resolves the RAG host's human-readable name by cross-referencing `RAG_URL` against `lab-runner/inventory.json`, mapping IP addresses to hostnames for logging and display.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on training data and prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **SHA-256** | Secure Hash Algorithm 256-bit — cryptographic hash used to detect file changes between syncs |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without GPU overhead |
| **Qdrant** | An open-source vector database optimized for similarity search on high-dimensional vectors |
| **Cosine Similarity** | A measure of similarity between two vectors (0 to 1) based on the angle between them |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints |
| **Top-K** | The number of most-similar results returned from a vector search |
| **Sidecar** | An auxiliary service running alongside the main application, providing a supporting function (here, knowledge retrieval) |
| **Upsert** | Update or insert — a database operation that creates a record if it doesn't exist, or updates it if it does

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:52 AM EST.*
