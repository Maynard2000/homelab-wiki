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

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

Each document is SHA-256 hashed (first 16 chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key exists in previous hashes but not in current collection → deleted from Qdrant via `FilterSelector`.
3. **Unchanged files** — hash matches → skipped entirely.

A `--reset` flag wipes the collection and re-indexes everything from scratch.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph-aware splitting:

- Splits on double newlines into blocks.
- Merges short blocks (<90 chars) and headings with their following content.
- Oversized blocks are split with a sliding window (`size - overlap` step).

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

The BGE model is lightweight enough for edge deployment on the Orin Nano while providing strong semantic retrieval for technical documentation.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + reindex) |
| `/search` | POST | Query → top-K chunks |

The `/search` endpoint accepts a `query` string and `limit` (default 5), prepends the BGE query prefix, embeds the query, and returns the most similar chunks from Qdrant.

## 3. Deployment & Wiring

### Ports & Network

- **Qdrant**: `localhost:6333` (HTTP) on `orin-nano` — not exposed externally.
- **RAG server** (`server.py`): FastAPI app, typically on port 8000 (configurable via `RAG_URL` in `config.py`).
- **Sync client**: Runs on the control node, reaches the server over the LAN.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically includes `rag_search` in the matched tools list, ensuring the agent always has access to grounded knowledge before responding. The gate scores available tools by stem-matching against the registry, but core grounding tools are unconditionally appended.

### Playbook & Migration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying the RAG stack to `orin-nano`. It installs Qdrant, sets up the FastEmbed cache directory, and configures the Python environment with `qdrant-client` and `fastembed` dependencies.

### Operational Notes

- **No systemd unit shown in source** — the server is likely managed via a process supervisor or manual launch. The `ensure_collection()` call at import time guarantees the collection exists on startup.
- **Point IDs** are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.
- **Normalization hash** (whitespace-collapsed [SHA-256](/06-learning/how-rag-works)) is stored in each point's payload for deduplication at the chunk level.
- The sync tool is registered as `TOOL_NAME = "sync_rag"` in the Raphael tool registry, callable by the agent or via CLI.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant docs at query time and injecting them into an LLM prompt for grounded answers. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy GPU dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dimensional vectors. |
| **Cosine similarity** | A measure of how similar two vectors are (1 = identical direction, 0 = unrelated). Used to rank retrieved chunks. |
| **Upsert** | Update or insert — if a point ID exists, it's replaced; otherwise it's created. |
| **Sidecar** | A helper process running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **Chunk overlap** | Repeating a small

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:00 AM EST.*
