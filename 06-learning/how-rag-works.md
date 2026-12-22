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

### Document Sources

| Source | Location | Method |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

### Sync Client (`sync_rag.py`)

The sync client performs **incremental indexing** using SHA-256 content hashes:

- **Hash cache** stored at `~/.cache/raphael_rag_hashes.json`
- On each run, it computes a digest of every document's text
- Only documents whose hash changed (or all docs on `--reset`) are sent to the server
- Stale documents (keys present in the old hash cache but absent from the current scan) are explicitly deleted from the index

All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### Server (`server.py`)

The FastAPI server on `orin-nano` handles two operations:

**Indexing (`POST /index`):**
- Accepts a list of `{source, path, text}` documents
- Chunks each document via `chunk_markdown()` — splits on double-newlines, merges short blocks and headings, respects a 900-character target with 140-character overlap
- Embeds each chunk using **FastEmbed** with model `BAAI/bge-small-en-v1.5` (384-dimensional vectors)
- Prepends a source label `[source/path]` to the embed input for better retrieval
- Upserts into Qdrant collection `homelab_knowledge` with cosine distance

**Search (`POST /search`):**
- Accepts a query string and limit (default 5)
- Prepends the BGE query prefix: `"Represent this sentence for searching relevant passages: "`
- Embeds the query, runs cosine similarity search against [Qdrant](/06-learning/how-rag-works)
- Returns top-K chunks with their source metadata

**Health (`GET /health`):**
- Returns status, node name, model, and current point count

### Key Configuration Values

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Chunk size | 900 chars |
| Chunk overlap | 140 chars |
| FastEmbed cache | `/opt/raphael-rag/cache` |
| Qdrant endpoint | `http://localhost:6333` |

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Port | Role |
|---|---|---|
| Qdrant | 6333 | Vector storage & search |
| `server.py` (FastAPI) | Configured via `RAG_URL` | Index & search API |

The `RAG_URL` is imported from `config.py` on the control node and points to the `orin-nano` FastAPI server. The server itself connects to Qdrant on `localhost:6333`.

### Integration with Raphael Agent

The RAG system integrates into the agent's capability gate (`capability_gate.py`) as a **core grounding tool**. The tool `rag_search` is always included in the matched tools list regardless of user intent, ensuring every response is grounded in retrieved context. It sits alongside `read_inventory`, `read_file`, `repo_map`, `grep_repo`, `wiki_search`, and other grounding tools.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (typically via Docker or systemd)
2. **`server.py`** is deployed to `orin-nano` with FastEmbed cache pre-populated at `/opt/raphael-rag/cache`
3. **`sync_rag.py`** runs on the control node, invoked by the Raphael agent or manually
4. The collection is auto-created on first server start via `ensure_collection()`

### Incremental Update Flow

```
sync_rag.py run()
  ├── Collect docs from 3 sources
  ├── Compare SHA-256 hashes against cache
  ├── POST changed docs to /index
  ├── POST deletions for stale docs
  └── Write new hash cache to disk
```

The `reset=True` flag wipes the entire collection and re-indexes everything — useful after model changes or major content restructuring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an answer, grounding LLM output in real data |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for semantic chunking of source files |
| **SHA-256** | Secure Hash Algorithm (256-bit) — used here to detect file changes via content hashing |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional vectors |
| **Cosine similarity** | A measure of similarity between two vectors (0–1 range), used to rank search results |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints |
| **Upsert** | Update or insert — a database operation that adds new records or updates existing ones |
| **Sidecar** | An auxiliary service running alongside the main application, providing supporting functionality |
| **Top-K** | The number of most-relevant results returned from a search (default 5 in this system) |
| **Chunk overlap** | A sliding window technique where

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:23 AM EST.*
