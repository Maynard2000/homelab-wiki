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

### Document Sources

| Source | Location | File Types |
|--------|----------|------------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH → `/opt/otterwiki/app-data/repository` | `.md` |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5` — a 384-dimensional embedding model optimized for retrieval. Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the model's training objective. The model cache lives at `/opt/raphael-rag/cache`.

### Chunking Strategy

`chunk_markdown()` splits documents into ~900-character chunks with 140-character overlap. It respects Markdown structure by:

- Keeping headings attached to their following content
- Merging short blocks (<90 chars) with the preceding block
- Sliding-window splitting for oversized blocks

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources
2. Computes a 16-character hex digest per document
3. Compares against the previous cache — only changed/new docs are indexed
4. Detects deleted files (keys present in cache but absent from current scan) and removes their points from [Qdrant](/06-learning/how-rag-works)

This makes periodic re-indexing cheap even as repos grow.

### Qdrant Collection

The collection `homelab_knowledge` is created with cosine distance and 384-dimension vectors. Each point stores:

- **id**: MD5 of `source:path:chunk_index`
- **vector**: embedding output
- **payload**: `source`, `path`, `chunk`, `hash`, `text`

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |

Qdrant itself listens on `localhost:6333` on `orin-nano`. The FastAPI server (`server.py`) binds to the node's network interface and is referenced via the `RAG_URL` config variable on the control node.

### Sync Invocation

The sync tool is registered as `sync_rag` in the Raphael tool registry. It can be called with `reset=True` for a full rebuild or left at default for incremental updates. The tool description:

> "Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."

### Integration with Capability Gate

The `capability_gate.py` module routes user prompts. When it detects keywords like "lesson", "incident", or "root cause", it classifies the intent as `ACTION_AVAILABLE` and matches `rag_search` as the tool — triggering a vector search before the LLM generates a response. This ensures the agent consults indexed knowledge before answering infrastructure questions.

### Wiki Document Collection

Wiki docs are fetched via SSH (`run_ssh`) to the OtterWiki host. A remote Python one-liner walks the repository directory, reads all `.md` files, and returns them as JSON. This avoids needing a local clone of the wiki repo on the control node.

### Redaction

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials never enter the vector store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Qwen) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking of code files. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings with fast approximate nearest-neighbor search. |
| **Cosine Similarity** | A measure of similarity between two vectors based on the cosine of the angle between them; 1.0 = identical, 0.0 = unrelated. |
| **Top-K** | The number of most-similar results returned from a vector search (default 5 in this system). |
| **Sidecar** | An auxiliary service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection during incremental sync. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **Payload** | Metadata stored alongside a vector in Qdrant (source, path, chunk text) enabling filtered retrieval and result display. |
| **Capability Gate** | A routing layer that classifies user intent and selects which tools to invoke before the LLM responds. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:34 PM EST.*
