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
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH to `WIKI_HOST` | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text.
2. Compares against the previous cache — only changed or new documents are sent.
3. Detects stale keys (files deleted or renamed) and issues delete requests.
4. Supports a `--reset` flag for full re-indexing.

### Server-Side Chunking (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph-boundary splitting (`\n{2,}`), then merges short blocks and headings with their following content. Oversized blocks are split with the configured step size.

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The embedding input is prefixed with `[source/path]` metadata and the BGE query prefix for search queries.

### Qdrant Collection

The collection `homelab_knowledge` stores points with this payload schema:

| Field | Purpose |
|-------|---------|
| `source` | Origin repo name |
| `path` | Relative file path |
| `chunk` | Chunk index within file |
| `hash` | Normalized content hash |
| `text` | Raw chunk text |

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

### Integration with Raphael Agent

The `capability_gate.py` module lists `rag_search` as a **core grounding tool** — it's always included in the matched tools set regardless of user intent. This ensures every Raphael response can be grounded in indexed knowledge.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Method | Purpose |
|----------|------|--------|---------|
| FastAPI server | Configured via `RAG_URL` | HTTP | `/index`, `/search`, `/health` |
| Qdrant | `localhost:6333` | HTTP | Vector storage & search |

The FastAPI server (`server.py`) runs on `orin-nano` and connects to Qdrant on localhost. The sync client reaches the server over the network using the `RAG_URL` config variable.

### Key Environment Variables

- `FASTEMBED_CACHE_PATH` — set to `/opt/raphael-rag/cache` for model caching.
- `RAG_URL` — imported from `config.py`, points to the FastAPI endpoint.
- `WIKI_HOST` — SSH target for OtterWiki document collection.

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` handles deployment to `orin-nano`. It provisions Qdrant, installs Python dependencies (`qdrant-client`, `fastembed`), and sets up the FastAPI server as a service. The playbook uses `qdrant_client` imports (`PointStruct`, `VectorParams`) for collection initialization.

### Health Check

The `/health` endpoint returns the node name, model identifier, and current point count — useful for monitoring and verifying sync completion.

### Search Flow

When Raphael needs context, it calls `rag_search` which hits `POST /search` with a query string and optional `limit` (default 5). The server embeds the query with the BGE prefix, performs cosine similarity search in Qdrant, and returns the top-K chunks with their source metadata for prompt injection.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an LLM response, grounding answers in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models by Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors |
| **Cosine similarity** | A measure of vector similarity (0–1) based on the angle between two vectors; used to rank retrieved chunks by relevance |
| **Sidecar** | An auxiliary service running alongside the main application, providing supplementary capability (here: knowledge retrieval) |
| **Upsert** | Update or insert — if a point ID exists, update it; otherwise create it. Ensures idempotent indexing |
| **Top-K** | The number of most-similar results returned from a vector search (default 5 in this system) |
| **Chunk overlap** | A sliding window technique where consecutive chunks share some text (140 chars here) to avoid losing context at boundaries |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes between sync runs |
| **Payload** | In Qdrant, the metadata attached to each vector point (source

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:47 AM EST.*
