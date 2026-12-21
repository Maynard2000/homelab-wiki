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

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync via Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text
2. Compares against the previous cache
3. Only sends **changed or new** documents to the server
4. Detects and deletes stale entries (files removed since last sync)

A `reset=True` flag forces a full rebuild, clearing the Qdrant collection first.

### Server-Side Chunking (`server.py`)

The FastAPI server on `orin-nano` handles indexing with a custom `chunk_markdown()` function:

- **Chunk size:** 900 characters
- **Overlap:** 140 characters between chunks
- **Smart merging:** Headings and short blocks (<90 chars) are merged with the following block to preserve context
- **Oversized blocks:** Split with sliding window using the overlap step

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The embedding input is prefixed with `[source/path]` metadata for better retrieval context.

### Qdrant Collection

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |
| Point ID | MD5 of `source:path:chunk_index` |
| Payload fields | source, path, chunk, hash, text |

The server exposes three endpoints:

- `GET /health` — returns status, model name, and point count
- `POST /index` — accepts `IndexReq` with docs list and optional reset flag
- `POST /search` — accepts `SearchReq` with query string and limit (default 5)

### BGE Query Prefix

When searching, the query is prefixed with `"Represent this sentence for searching relevant passages: "` — a requirement of the BGE model family for optimal retrieval quality.

## 3. Deployment & Wiring

### Ports & Services

| Service | Host | Port | Role |
|---------|------|------|------|
| Qdrant | `orin-nano` | 6333 | Vector store |
| FastAPI server | `orin-nano` | (via RAG_URL) | Index/search API |

The `RAG_URL` is configured in `config.py` and points to the FastAPI server on `orin-nano`. The server connects to Qdrant via `localhost:6333`, keeping vector traffic off-network.

### FastEmbed Cache

The embedding model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` environment variable). This avoids re-downloading the model on restart.

### Integration with Raphael Agent

The `capability_gate.py` module determines when RAG should be invoked. If `rag_search` is in the tool registry and the user prompt contains keywords like "lesson", "oom", "incident", or "root cause", the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search`, `read_file`, and `grep_repo` tools.

The `_top_candidates()` function scores available tools against the user prompt using stem matching — tool names get 3× weight, descriptions get 2× — to select the most relevant tools for the current request.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects docs from all three sources
2. Diffs against hash cache
3. POSTs changed docs to `{RAG_URL}/index`
4. Updates the local hash cache file

The wiki collection step uses `run_ssh()` to execute a Python one-liner on the wiki host, returning JSON of all `.md` files. This avoids needing a local clone of the wiki repository.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG server to `orin-nano`, importing `PointStruct`, `VectorParams`, and setting the FastEmbed cache path.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on training data and prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models (`BAAI/bge-small-en-v1.5` used here) optimized for retrieval tasks |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **Cosine similarity** | A measure of similarity between two vectors (0–1 range) based on the angle between them |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints |
| **Chunk** | A segment of a document (here ~900 chars) that is individually embedded and stored for retrieval |
| **Overlap** | Shared characters between consecutive

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:45 PM EST.*
