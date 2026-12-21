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

| Source | Method | Allowed Extensions |
|--------|--------|--------------------|
| `homelab-iac` | Local filesystem scan | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem scan | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped. All collected text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### Incremental Sync via SHA-256 Hash Cache

Each document is hashed (SHA-256, first 16 hex chars) and compared against `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are sent to the server. Deleted files (present in cache but absent from current scan) are explicitly removed from Qdrant via filtered deletes. A `--reset` flag forces a full rebuild.

### Server-Side Chunking & Embedding

`server.py` runs a FastAPI app on `orin-nano` with these key parameters:

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine similarity |
| Chunk size | 900 characters |
| Chunk overlap | 140 characters |
| Qdrant endpoint | `http://localhost:6333` |
| FastEmbed cache | `/opt/raphael-rag/cache` |

The `chunk_markdown()` function splits on double newlines, merges short blocks (headings, separators, blocks under 90 chars) with their successors, then packs blocks into ~900-char chunks. Blocks exceeding the chunk size are split with 140-char overlap to preserve context at boundaries.

Each chunk is embedded with a **source-prefixed input** — `[source/path]\n{chunk_text}` — which helps the model associate semantic content with its origin. The BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time for asymmetric retrieval quality.

### Point Structure in Qdrant

Each indexed chunk becomes a `PointStruct` with:

- **ID**: MD5 of `source:path:chunk_index`
- **Vector**: 384-dim embedding from [FastEmbed](/06-learning/how-rag-works)
- **Payload**: `source`, `path`, `chunk` (index), `hash` (normalized SHA-256), `text` (raw chunk)

This payload enables filtered queries — e.g., searching only within `homelab-iac` or a specific file path.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Purpose |
|----------|------|---------|
| `server.py` (FastAPI) | Configured via `RAG_URL` | `/index`, `/search`, `/health` |
| Qdrant | `localhost:6333` | Vector storage (same host) |

The `RAG_URL` is defined in `config.py` and points to the `orin-nano` FastAPI instance. Qdrant binds to localhost only — it's never exposed externally.

### API Endpoints

- **`GET /health`** — Returns status, node name, model, and point count.
- **`POST /index`** — Accepts `{"docs": [...], "reset": bool}`. Deletes existing points for each doc before upserting new chunks.
- **`POST /search`** — Accepts `{"query": str, "limit": int}`. Returns top-K chunks by cosine similarity.

### Integration with Raphael Agent

The `capability_gate.py` module determines when RAG should be invoked. If the user's prompt contains keywords like "lesson", "incident", "root cause", or "OOM", and `rag_search` is in the tool registry, the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search` alongside `read_file` and `grep_repo`. This ensures infrastructure knowledge is retrieved before the LLM attempts an answer.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects docs from all three sources
2. Compares hashes against the cache file
3. POSTs changed docs to `{RAG_URL}/index`
4. POSTs deletions for stale entries
5. Writes the updated hash cache

The sync can run on a schedule or be triggered manually. The `_rag_node_label()` helper resolves the RAG URL hostname to a friendly `hostname (IP)` label using `lab-runner/inventory.json`.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` provisions Qdrant on `orin-nano`, installing the `qdrant-client` Python package and configuring `FASTEMBED_CACHE_PATH` in the environment. This ensures the embedding model cache persists across restarts and doesn't re-download on every sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground answers in real data. |
| **LLM** | Large Language Model — the AI model (e.g., Qwen 2.5) that generates text responses. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG pipelines. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without GPU dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models (`BAAI/bge-small-en-v1.5` here) optimized for retrieval tasks. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:28 PM EST.*
