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

### Advanced Pattern: Graph-Augmented Code RAG

For source files, standard token-count chunking is insufficient. The homelab's code-audit pipeline uses **[AST](/06-learning/how-rag-works) (Abstract Syntax Tree) boundaries** for semantic chunking, with a dual-index strategy:

- **Vector Index:** Embed each AST chunk using a code-trained model. Store in Qdrant on `orin-nano`.
- **Structural Index:** Build a directed graph where edges are "calls", "imports", "inherits", "references". Store as adjacency lists alongside vectors.

This dual indexing doubles storage and adds write latency but is necessary because pure vector search on code returns semantically similar but structurally irrelevant results (e.g., matching a comment instead of the actual call site).

## 2. Configuration & Components

### Key Files & Services

| Component | Location | Role |
|-----------|----------|------|
| `sync_rag.py` | `homelab-iac` | Client-side indexer |
| `server.py` | `orin-nano` | FastAPI RAG server |
| Qdrant | `localhost:6333` | Vector database |
| Hash cache | `~/.cache/raphael_rag_hashes.json` | Incremental sync state |

### sync_rag.py — The Indexing Client

This script runs on the control node and handles three document sources:

1. **`homelab-iac`** — local repo at `~/homelab-iac`
2. **`lab-runner`** — local repo at `~/lab-runner`
3. **OtterWiki** — remote wiki at `/opt/otterwiki/app-data/repository` (fetched via SSH)

**Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`

**Skip directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`

**Incremental sync logic:** Each document is SHA-256 hashed (first 16 chars). The script compares against `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are sent to the server. Stale documents (keys present in cache but absent from current collection) are deleted.

All text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### server.py — The RAG Sidecar

Running on `orin-nano`, this FastAPI application provides three endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset documents |
| `/search` | POST | Cosine similarity search |

**Embedding model:** `BAAI/bge-small-en-v1.5` via FastEmbed (384-dimensional vectors, cosine distance).

**Chunking strategy (`chunk_markdown`):**
- Split on double-newline boundaries
- Merge short blocks (<90 chars) and headings with following content
- Target chunk size: **900 characters** with **140-character overlap**
- Oversized blocks are split with the configured step size

**Indexing process:**
1. Each document is chunked via `chunk_markdown()`
2. Embed input is prefixed with `[source/path]` for context
3. Point IDs are MD5 hashes of `source:path:chunk_index`
4. Payloads store source, path, chunk index, normalized hash, and raw text
5. Existing points for the same source+path are deleted before upsert (unless `reset=True`)

**Search process:** The query is prefixed with `"Represent this sentence for searching relevant passages: "` (the BGE query prefix), embedded, and matched against Qdrant using cosine similarity. Results return the top-K chunks with their metadata.

### Integration with Raphael

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple, meaning RAG search is **always available** to the agent regardless of prompt content. This ensures every response can be grounded in current infrastructure state.

## 3. Deployment & Wiring

### Ports & Network

| Service | Port | Binding |
|---------|------|---------|
| Qdrant | 6333 | localhost only |
| FastAPI server | Configured via `RAG_URL` | orin-nano |

The Qdrant instance binds to localhost on `orin-nano`, accessible only by the co-located FastAPI server. External access flows through the FastAPI endpoints.

### Environment & Cache

- FastEmbed model cache: `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`)
- Qdrant storage: managed by Qdrant's own persistence (excluded from sync via `SKIP_PARTS`)
- Hash cache: `~/.cache/raphael_rag_hashes.json` on the control node

### Sync Operations

**Full rebuild:** Call `sync_rag.run(reset=True)` — deletes the entire Qdrant collection and re-indexes all documents.

**Incremental update:** Call `sync_rag.run()` — only changed documents are indexed, stale documents are removed.

**Wiki sync:** The wiki is fetched via SSH (`run_ssh`) to `WIKI_HOST`, executing a Python one-liner that collects all `.md` files from the OtterWiki repository directory. Results are JSON-serialized and returned to the control node.

### Deployment via Ansible

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying the RAG stack to `orin-nano`, including Qdrant setup and the FastAPI server configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on training data and prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking |
| **FastAPI** | A Python web framework used to build the RAG server's HTTP API |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally |
| **Qdrant** | An open-source vector database that stores embeddings and performs

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:50 AM EST.*
