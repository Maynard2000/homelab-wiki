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
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` | `.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped.

### Incremental Sync via Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest changed are re-indexed. Stale documents (keys present in the previous cache but absent from the current scan) are deleted from Qdrant via `_delete_doc_points()`. A `reset=True` flag forces a full wipe-and-rebuild.

### Chunking Strategy

`server.py` uses `chunk_markdown()` with a **900-character target** and **140-character overlap**. The algorithm:

1. Split on double-newline boundaries into blocks.
2. Merge short blocks (<90 chars) or blocks following headings into the previous block.
3. Accumulate blocks until the 900-char limit is hit.
4. Oversized blocks are split with the configured overlap to preserve context at boundaries.

### Embedding Model

The server uses **FastEmbed** with `BAAI/bge-small-en-v1.5` — a 384-dimensional model optimized for retrieval. The model cache is pinned to `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time to align with the model's asymmetric retrieval training.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` with cosine distance. Each point stores:

- **id**: MD5 of `source:path:chunk_index`
- **vector**: 384-dim embedding
- **payload**: `source`, `path`, `chunk`, `hash`, `text`

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset collection) |
| `/search` | POST | Cosine similarity search, returns top-K |

## 3. Deployment & Wiring

### Ports & Network

| Service | Host | Port |
|---------|------|------|
| Qdrant | `orin-nano` | `6333` |
| RAG server (FastAPI) | `orin-nano` | Configured via `RAG_URL` |

The `RAG_URL` is defined in `config.py` and points to the FastAPI server on `orin-nano`. The sync client resolves the hostname from `lab-runner/inventory.json` for logging.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects docs from all three sources.
2. Compares hashes against the cache.
3. POSTs changed documents to `{RAG_URL}/index`.
4. Deletes stale entries.
5. Writes the updated hash cache.

### Capability Gate Integration

The `capability_gate.py` module determines when RAG search is needed. If the user's prompt contains keywords like "lesson", "oom", "incident", or "root cause", the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search`, `read_file`, and `grep_repo` tools. This prevents unnecessary LLM calls for pure reasoning while ensuring infrastructure questions always hit the knowledge base first.

### Playbook Migration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying the RAG stack to `orin-nano`, including Qdrant setup and environment configuration (`FASTEMBED_CACHE_PATH`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a pattern where relevant documents are fetched at query time and injected into an LLM prompt to ground answers in real data. |
| **LLM** | Large Language Model — the neural network that generates text based on token sequences. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without GPU dependencies. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors. |
| **Cosine Similarity** | A measure of similarity between two vectors based on the cosine of the angle between them (1 = identical, 0 = orthogonal). |
| **FastAPI** | A modern Python web framework used here to expose the RAG server's `/index`, `/search`, and `/health` endpoints. |
| **SHA-256** | A cryptographic hash function used to detect document changes between sync runs. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Sidecar** | An auxiliary service deployed alongside a primary service (here, the RAG server runs beside the main Raphael agent). |
| **Top-K** | The number of most-similar results returned from a vector search (default: 5 in this system). |
| **Overlap** | A sliding-window technique where consecutive chunks share trailing characters to avoid losing context at chunk boundaries. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:12 PM EST.*
