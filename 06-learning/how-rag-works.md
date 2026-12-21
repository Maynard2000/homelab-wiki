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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from wherever the agent operates.

## 2. Configuration & Components

### Embedding Model

The server uses **BAAI/bge-small-en-v1.5** via the `fastembed` library. This produces 384-dimensional vectors. At query time, a prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to the user's query to align with the model's asymmetric retrieval training.

### Chunking Strategy

`chunk_markdown()` splits documents into ~900-character chunks with 140-character overlap. The algorithm:

1. Split on double-newline boundaries (paragraphs).
2. Merge short blocks (<90 chars) or heading-only blocks into the next block.
3. Accumulate blocks until the 900-char limit; overflow blocks are split with sliding-window overlap.

Each chunk is stored with a normalized [SHA-256](/06-learning/how-rag-works) hash (whitespace-collapsed) for deduplication.

### Document Collection (`sync_rag.py`)

| Source | Method | Filter |
|--------|--------|--------|
| `homelab-iac` | Local `rglob` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local `rglob` | Same extensions |
| `otterwiki` | SSH to wiki host | All `.md` files |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync

A hash cache at `~/.cache/raphael_rag_hashes.json` tracks per-document SHA-256 digests. On each run:

- **New/changed files** → indexed (old points deleted by source+path filter).
- **Deleted files** → stale keys detected, points removed from [Qdrant](/06-learning/how-rag-works).
- **Unchanged files** → skipped entirely.

A `reset=True` flag wipes the collection and re-indexes everything from scratch.

### Server Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, top-K |

The Qdrant collection is named `homelab_knowledge` with cosine distance and 384-dim vectors.

## 3. Deployment & Wiring

### Ports & Services

| Component | Host | Port |
|-----------|------|------|
| Qdrant | `orin-nano` | 6333 |
| RAG server (FastAPI) | `orin-nano` | Configured via `RAG_URL` |
| Control node | Local | Runs `sync_rag.py` |

The server connects to Qdrant at `http://localhost:6333` — both run on the same Orin Nano device. The FastAPI cache path is set to `/opt/raphael-rag/cache` for the embedding model.

### Integration with Raphael Agent

The `capability_gate.py` module determines when to invoke RAG. If the user's prompt contains keywords like "lesson", "incident", "root cause", or "OOM", the gate classifies intent as `ACTION_AVAILABLE` and routes to `rag_search`. The tool registry must include `rag_search` for this path to activate.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` provisions Qdrant on the Orin Nano using `qdrant-client` (importing `PointStruct`, `VectorParams`). The environment variable `FASTEMBED_CACHE_PATH` is set during provisioning to ensure the embedding model is cached locally.

### Operational Flow

1. **Provision**: Ansible playbook installs Qdrant + FastAPI server on `orin-nano`.
2. **Initial sync**: Run `sync_rag.py` with `reset=True` to build the full index.
3. **Incremental updates**: Cron or manual invocation of `sync_rag.py` (no reset) pushes only changed docs.
4. **Query time**: Raphael agent calls `POST /search` with the user's question, receives top-K chunks, and injects them into the LLM context window.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt to ground answers in real data. |
| **LLM** | Large Language Model — the neural network that generates text based on learned weights and provided context. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG pipelines. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **BAAI/bge-small-en-v1.5** | The specific embedding model used here — a 384-dimensional, English-optimized model from BAAI's BGE family. |
| **Cosine similarity** | A measure of vector similarity (0–1) based on the angle between two vectors; used to rank retrieved chunks by relevance. |
| **Top-K** | The number of most-relevant results returned from a vector search. |
| **Chunk overlap** | Repeating a small portion of text between consecutive chunks so context isn't lost at boundaries. |
| **Sidecar** | A companion service running alongside another service (here, the RAG server runs beside Qdrant on the same device). |
| **SHA-256** | A cryptographic hash function used to detect file changes between sync runs. |
| **Upsert** | A database operation that inserts a record if it's new, or updates it if it already exists. |
| **Capability gate** | A classification step that determines whether a user prompt requires live data retrieval (and which tool to invoke). |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:50 PM EST.*
