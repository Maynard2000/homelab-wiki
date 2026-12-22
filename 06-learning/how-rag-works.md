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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere.

## 2. Configuration & Components

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Method | Location |
|--------|--------|----------|
| `homelab-iac` | Local filesystem walk | `~/homelab-iac` |
| `lab-runner` | Local filesystem walk | `~/lab-runner` |
| `otterwiki` | SSH + remote Python | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

### Incremental Sync via SHA-256 Hashing

Each document's text is hashed with SHA-256 (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` stores previous hashes. On each sync run:

1. **New/changed files** — hash differs from cache → queued for indexing
2. **Unchanged files** — hash matches → skipped entirely
3. **Deleted files** — key exists in cache but not in current scan → deleted from Qdrant via `_delete_doc_points()`
4. **Full reset** — pass `reset=True` to wipe and rebuild from scratch

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph boundaries (`\n\n`) as split points, merging short blocks (<90 chars) and headings with their following content. Oversized blocks are split with a sliding window.

Each chunk is embedded using **FastEmbed** with the `BAAI/bge-small-en-v1.5` model (384-dimensional vectors, cosine distance). The embed input is prefixed with `[source/path]` for context. A BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is applied at search time.

### Qdrant Collection

- **Collection name:** `homelab_knowledge`
- **Vector config:** 384 dimensions, cosine distance
- **Point ID:** MD5 hash of `source:path:chunk_index`
- **Payload fields:** `source`, `path`, `chunk`, `hash`, `text`

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (supports `reset`) |
| `/search` | POST | Cosine similarity search, top-K |

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant:** `localhost:6333` on `orin-nano` (not exposed externally)
- **FastAPI server:** Runs on `orin-nano`, accessed via `RAG_URL` configured in `config.py`
- **Wiki SSH:** `sync_rag.py` SSHes to `WIKI_HOST` to pull markdown files from OtterWiki's repository

### FastEmbed Cache

The embedding model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` environment variable). This avoids re-downloading the model on each restart.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple — meaning it's **always available** to the agent regardless of prompt content. When the agent needs factual grounding about infrastructure, it calls `rag_search`, which hits the `/search` endpoint and returns the top-K relevant chunks.

### Sync Invocation

`sync_rag.py` exposes a `run(reset=False)` function. It:
1. Collects all docs from the three sources
2. Compares hashes against cache
3. POSTs changed docs to `RAG_URL/index`
4. Deletes stale entries from [Qdrant](/06-learning/how-rag-works)
5. Updates the local hash cache

The sync can be triggered manually or via scheduled automation. The `reset` flag forces a full rebuild — useful after major repo restructuring or model changes.

### Redaction

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials never enter the vector store.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **SHA-256** | Secure Hash Algorithm (256-bit) — used here to detect file changes via content hashing |
| **MD5** | Message Digest 5 — used for generating stable point IDs in Qdrant |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without GPU dependencies |
| **BGE** | BAAI General Embeddings — the family of embedding models (`bge-small-en-v1.5`) used here |
| **Qdrant** | An open-source vector database optimized for similarity search |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors (lower = more similar) |
| **Top-K** | The number of most-similar results returned from a vector search |
| **Sidecar** | An auxiliary service running alongside the main application, providing supplementary capability |
| **Upsert** | Update or Insert — a database operation that creates new records or updates existing ones |
| **Payload** | Metadata stored alongside a vector in Qdrant (source, path, chunk text, etc.) |
| **Overlap** | In chunking, the repeated characters between consecutive chunks to preserve context at boundaries |
| **Incremental Sync** | Only processing files that changed since the last sync, rather than rebuilding everything |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:25 AM EST.*
