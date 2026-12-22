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
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

### Incremental Sync & Hash Cache

Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest changed are re-indexed. Stale documents (keys present in the old cache but absent from the current scan) are explicitly deleted from Qdrant. A `reset=True` flag wipes the entire collection and re-indexes everything.

### Chunking Strategy

`server.py` uses `chunk_markdown()` with these parameters:

- **Chunk size:** 900 characters
- **Overlap:** 140 characters
- **Logic:** Splits on double-newlines, merges short blocks (<90 chars) or blocks following headings/thematic breaks into the next chunk. Oversized blocks are split with sliding-window overlap.

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model

The server uses **FastEmbed** with `BAAI/bge-small-en-v1.5` — a 384-dimensional model optimized for retrieval. Query inputs are prefixed with `"Represent this sentence for searching relevant passages: "` (the BGE convention). The model cache lives at `/opt/raphael-rag/cache`.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` with cosine distance. Each point stores:

- **ID:** MD5 of `source:path:chunk_index`
- **Vector:** 384-dim embedding
- **Payload:** `source`, `path`, `chunk` (index), `hash` (normalized text hash), `text` (raw chunk)

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K chunks |

### Integration with Raphael Agent

The `capability_gate.py` module lists `rag_search` as a **core grounding tool** — it's always included in the matched tool set regardless of prompt content. This ensures every Raphael response is grounded in retrieved context before the LLM generates an answer.

## 3. Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `orin-nano` | 6333 | HTTP |
| RAG Server (FastAPI) | `orin-nano` | Configured via `RAG_URL` | HTTP |

The sync client reaches the server via `RAG_URL` (defined in `config.py`). The server connects to Qdrant on `localhost:6333` — no external exposure needed.

### File Layout on `orin-nano`

- **Server code:** `server.py` (FastAPI app)
- **Embedding cache:** `/opt/raphael-rag/cache`
- **[Qdrant](/06-learning/how-rag-works) storage:** Managed by Qdrant's own data directory

### Sync Client Execution

`sync_rag.py` runs on the control node (where Raphael operates). It:

1. Collects docs from local repos and remote wiki via [SSH](/glossary#ssh)
2. Compares hashes against `~/.cache/raphael_rag_hashes.json`
3. POSTs changed/new docs to `{RAG_URL}/index`
4. POSTs deletions for stale entries
5. Writes the updated hash cache

The `run()` function accepts `reset=True` for a full rebuild.

### Wiki Document Retrieval

Wiki docs are fetched by SSH-ing into `WIKI_HOST` and running an inline Python script that walks `/opt/otterwiki/app-data/repository` for `.md` files, outputting JSON. This avoids needing a local clone of the wiki repo.

### Redaction

All document text passes through `redact_text()` before indexing — secrets and sensitive values are stripped before they ever reach the vector store.

### Operational Notes

- The server auto-creates the collection on startup if it doesn't exist.
- Point IDs are deterministic ([MD5](/06-learning/how-rag-works) of source/path/chunk), so re-indexing the same chunk overwrites rather than duplicates.
- The `/search` endpoint accepts a `limit` parameter (default 5) controlling how many chunks are returned for prompt injection.
- The system is designed for periodic re-sync (e.g., after git pulls or wiki edits), not real-time streaming.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents at query time and injects them into an LLM prompt for grounded answers. |
| **LLM** | Large Language Model — the AI model (e.g., GPT-4) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Cosine Similarity** | A metric measuring the angle between two vectors; used here to rank how semantically close a query is to stored chunks. |
| **FastAPI** | A modern Python

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:07 PM EST.*
