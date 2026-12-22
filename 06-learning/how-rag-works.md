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

| Source | Location | Method |
|--------|----------|--------|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` scan |
| `lab-runner` | `~/lab-runner` | Local `rglob` scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are explicitly excluded.

### Incremental Sync via SHA-256 Hash Cache

Each document's text is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key exists in previous cache but not in current scan → deleted from Qdrant via `_delete_doc_points()`.
3. **Unchanged files** — hash matches → skipped entirely.

A `--reset` flag forces a full rebuild (drops the collection and re-indexes everything).

### Chunking Strategy (`chunk_markdown`)

The server-side `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap:

- Splits on double-newline boundaries (paragraph breaks).
- Merges short blocks (<90 chars), headings, and horizontal rules with the next block.
- Oversized blocks are split with a sliding window (`size - overlap` step).

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Embedding lib | FastEmbed (ONNX-optimized) |
| Cache path | `/opt/raphael-rag/cache` |
| Vector DB | Qdrant at `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

### Server API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K chunks |

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant** listens on `localhost:6333` (HTTP) on `orin-nano`.
- **FastAPI server** (`server.py`) binds to a port on `orin-nano`, reachable by the control node via `RAG_URL` (configured in `config.py`).
- The control node's `sync_rag.py` POSTs to `{RAG_URL}/index` and `{RAG_URL}/search`.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple — meaning every prompt automatically gets RAG search available. The agent calls `rag_search` to retrieve relevant chunks before composing an answer, ensuring responses are grounded in actual infrastructure state.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` provisions the Qdrant environment on `orin-nano`, setting up `FASTEMBED_CACHE_PATH` and ensuring the vector store is available before the RAG server starts.

### Operational Notes

- **Redaction**: All document text passes through `redact_text()` before indexing — secrets never enter the vector store.
- **Wiki sync**: Uses SSH (`run_ssh`) with a 12-second timeout to pull markdown from the OtterWiki repository, avoiding a direct filesystem mount.
- **[Idempotent](/glossary#idempotent) indexing**: The combination of deterministic point IDs and hash-based change detection means re-running sync is safe and cheap.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt so answers are grounded in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes. |
| **MD5** | A fast hash function; used here only for generating deterministic point IDs (not for security). |
| **FastEmbed** | A lightweight Python library that runs embedding models via ONNX Runtime for fast, CPU-friendly vector generation. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **Cosine Similarity** | A measure of how similar two vectors are (0–1 scale); used to rank retrieved chunks by relevance. |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints. |
| **Sidecar** | An auxiliary service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **Upsert** | Update-or-insert: if a point ID already exists, update it; otherwise create it. Makes indexing idempotent. |
| **Top-K** | The number of most-relevant results returned from a similarity search (default 5 in this system). |
| **Chunk Overlap** | Including a small tail of the previous chunk at the start of the next

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:57 PM EST.*
