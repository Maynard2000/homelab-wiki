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

| Source | Method | Location |
|--------|--------|----------|
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH into wiki host, read repo | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text.
2. Compares against the previous cache — only changed or new docs are sent to the server.
3. Detects deleted files (keys present in cache but absent from current scan) and issues delete requests.
4. Writes the updated hash cache for the next run.

A `--reset` flag forces a full re-index, clearing the Qdrant collection first.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph boundaries (`\n\n`) as primary split points, merging short blocks (<90 chars) or heading blocks with their successors to avoid orphaned fragments. Oversized blocks are split with a sliding window.

### Embedding Model

The server uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model (384-dimensional vectors, cosine distance). Each chunk is prefixed with its source path (`[source/path]`) before embedding, giving the vector spatial awareness of document origin. The model cache lives at `/opt/raphael-rag/cache`.

### Qdrant Collection

A single collection named `homelab_knowledge` stores all vectors. Each point carries a payload with `source`, `path`, `chunk` index, `hash`, and the raw `text`. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

### Search Endpoint

The `/search` endpoint accepts a query string and a `limit` (default 5). It prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a cosine-similarity search against Qdrant. Results are returned as ranked chunks with metadata.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Purpose |
|----------|------|---------|
| Qdrant | `localhost:6333` | Vector storage & search |
| `server.py` (FastAPI) | Configured via `RAG_URL` | `/index`, `/search`, `/health` |

The server binds on `orin-nano` and is accessed over the lab network. The `RAG_URL` is configured in `config.py` on the control node.

### Integration with Raphael Agent

The `capability_gate.py` module lists `rag_search` as a **core grounding tool** — it's always included in the matched tool set regardless of user intent. This ensures every Raphael response is grounded in retrieved context. The agent calls the `/search` endpoint, receives top-K chunks, and injects them into the LLM prompt before generating an answer.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It can be triggered manually or via periodic review. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Node Labeling

The `_rag_node_label()` helper resolves the RAG URL's hostname against `lab-runner/inventory.json` to produce a human-readable `hostname (IP)` label for logging and diagnostics.

### Health Check

The `/health` endpoint returns the node name, model identifier, and current point count — useful for monitoring whether the index is populated and the service is responsive.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors. |
| **Cosine similarity** | A measure of vector similarity (0–1) based on the angle between two vectors; used to rank retrieved chunks against a query. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection in incremental sync. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Sidecar** | An auxiliary service running alongside a primary service (here, the RAG server runs alongside the Raphael agent). |
| **Top-K** | The number of most-similar results returned from a vector search. |
| **Chunk overlap** | Repeating a small portion of text between consecutive chunks to preserve context at boundaries. |
| **Payload** | Metadata attached to each vector in Qdrant (source, path,

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:00 PM EST.*
