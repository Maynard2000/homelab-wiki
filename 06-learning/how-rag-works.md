# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation ([RAG](/06-learning/how-rag-works)) solves a fundamental [LLM](/06-learning/how-rag-works) limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

In this homelab, the RAG system serves as a **knowledge sidecar** running on `orin-nano`. It indexes canonical Git sources — `homelab-iac` and `lab-runner` — into a Qdrant vector database, then exposes a search API that the Raphael agent queries before answering questions.

### High-Level Data Flow

```
Documents (repos)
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

### Key Parameters

| Component | Setting | Value |
|---|---|---|
| Embedding model | FastEmbed | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | Qdrant | 384 |
| Distance metric | Qdrant | Cosine |
| Collection name | Qdrant | `homelab_knowledge` |
| Chunk size | `chunk_markdown()` | 900 chars |
| Chunk overlap | `chunk_markdown()` | 140 chars |
| Batch size | `sync_rag.py` | 15 docs/request |
| Hash cache | Local | `~/.cache/raphael_rag_hashes.json` |

### sync_rag.py — The Client

Runs on the control node. It:

1. **Collects documents** from `~/homelab-iac` and `~/lab-runner`, filtering to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`) and skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage`.
2. **Hashes each file** with [SHA-256](/06-learning/how-rag-works) (first 16 hex chars) and compares against a local cache. Only changed or new files are sent.
3. **POSTs batches** of up to 15 documents to `http://{ORIN_NANO_HOST}:8002/index`. The first batch includes a `reset: true` flag if a full rebuild is requested.
4. **Updates the hash cache** on success so subsequent runs are incremental.

### server.py — The Sidecar API

Runs on `orin-nano` as a FastAPI app. Three endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert chunks into Qdrant |
| `/search` | POST | Cosine similarity search |

**Chunking logic** (`chunk_markdown`): splits on double newlines, merges short blocks and headings with their following content, then packs blocks into ~900-character chunks with 140-character overlap. Oversized blocks are split at the step boundary.

**Indexing**: each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`. Before upserting, old points for the same source+path are deleted to prevent duplicates.

**Search**: the query is prefixed with `"Represent this sentence for searching relevant passages: "` (the BGE query prefix), embedded, and matched against Qdrant via cosine similarity. Returns the top-K chunks with their source metadata.

### capability_gate.py — Tool Routing

The `rag_search` tool is listed in `CORE_GROUNDING_TOOLS`, meaning it's **always included** in the matched tool set regardless of prompt content. This ensures the agent can always ground its answers in indexed knowledge.

## 3. Deployment & Wiring

### Ports & Network

| Service | Host | Port |
|---|---|---|
| Qdrant | `orin-nano` | 6333 |
| RAG server (FastAPI) | `orin-nano` | 8002 |

Qdrant runs locally on `orin-nano` (accessed via `localhost:6333`). The FastAPI server is exposed on port 8002 so the control node can push documents and query from the network.

### File Layout on orin-nano

- **FastEmbed cache**: `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var)
- **Qdrant storage**: managed by the Qdrant service (excluded from sync via `SKIP_PARTS`)

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (typically via Docker or systemd).
2. **server.py** is deployed to `orin-nano` and started as a FastAPI/uvicorn process on port 8002.
3. **sync_rag.py** lives in the Raphael tool registry on the control node. It's invoked as a tool call — the agent triggers it after repo changes or on demand.
4. **Incremental sync** is the default. Pass `reset=True` to wipe and rebuild the entire collection (useful after model changes or schema migrations).

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant dependencies (`qdrant-client`, `PointStruct`, `VectorParams`) and setting up the FastEmbed cache path on `orin-nano`.

### Operational Notes

- **Idempotent indexing**: re-running sync with no changes returns "RAG up-to-date: 0 changed files."
- **Timeout**: each batch POST has a 30-second timeout.
- **Error resilience**: file read errors are silently skipped; network errors return a failure message to the agent.
- **No secrets indexed**: `inventory.json` and `static/sw.js` are explicitly excluded from collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an answer, grounding the LLM in real data |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for semantic chunking |
| **API** | Application Programming Interface — how programs communicate over HTTP |
| **FastAPI** | A Python web framework used to build the RAG server's HTTP endpoints |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **Cosine similarity** | A measure of how similar two vectors are (0–1 scale); used to rank search results |
| **Embedding** | A numerical vector representation of text that captures semantic meaning |
| **Chunk** | A segment of a document (here ~900 chars) stored and retrieved individually |
| **Overlap** | Extra characters shared between consecutive chunks to

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:51 PM EST.*
