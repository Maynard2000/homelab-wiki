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
|---|---|---|
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH into wiki host | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync & Hash Cache

The sync process uses SHA-256 hashes (truncated to 16 hex chars) to detect changes. A hash cache at `~/.cache/raphael_rag_hashes.json` tracks the last-known digest per document. On each run:

1. **New or changed files** (hash mismatch) are queued for indexing.
2. **Deleted files** (present in cache but not on disk) are removed from [Qdrant](/glossary#qdrant) via filtered deletes.
3. **Unchanged files** are skipped entirely — no re-embedding cost.

A `--reset` flag forces a full rebuild, wiping the collection and re-indexing everything.

### Server-Side Chunking & Embedding

`server.py` runs as a FastAPI app on `orin-nano`. Its `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses paragraph-boundary splitting with smart merging: headings and short blocks (<90 chars) are glued to the next block to preserve context. Oversized blocks are split with sliding-window overlap.

Each chunk is embedded using **FastEmbed** with the model `BAAI/bge-small-en-v1.5` (384-dimensional vectors, cosine distance). The model cache lives at `/opt/raphael-rag/cache`. For search queries, a prefix `"Represent this sentence for searching relevant passages: "` is prepended to improve retrieval quality — a BGE-specific convention.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge`. Each point stores:

- **Vector**: 384-dim embedding
- **Payload**: `source`, `path`, `chunk` index, `hash`, and raw `text`

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, enabling idempotent upserts.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |

The server binds to `orin-nano` and is accessed via `RAG_URL` (configured in `config.py`). Qdrant itself listens on port `6333` on localhost only — no external exposure.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means **every user query** automatically gets RAG results injected — the agent doesn't need to explicitly decide to search. The capability gate matches user intent against the tool registry and always includes grounding tools like `rag_search`, `wiki_search`, and `read_file` in the matched set.

### Sync Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects docs from all three sources
2. Compares hashes against cache
3. POSTs changed docs to `RAG_URL/index`
4. Deletes stale entries
5. Updates the local hash cache

The wiki collection step SSHes into the wiki host and runs an inline Python script to gather all `.md` files as JSON, avoiding the need for a full repo clone on the control node.

### Key Configuration Values

| Setting | Value |
|---|---|
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Chunk size | 900 chars |
| Chunk overlap | 140 chars |
| Collection name | `homelab_knowledge` |
| Hash cache path | `~/.cache/raphael_rag_hashes.json` |
| FastEmbed cache | `/opt/raphael-rag/cache` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an answer, grounding the LLM in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for semantic chunking in code-aware RAG |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models from Beijing Academy of AI; `bge-small-en-v1.5` is the small English variant |
| **Qdrant** | An open-source vector database optimized for similarity search |
| **Cosine similarity** | A measure of how similar two vectors are (0–1 scale), used to rank retrieved chunks against a query |
| **Upsert** | Update or insert — if the point ID exists, update it; otherwise create it |
| **SHA-256** | A cryptographic hash function used here to detect file changes without re-reading unchanged content |
| **Sidecar** | An auxiliary service running alongside the main application, providing supplementary capability (here, knowledge retrieval) |
| **Top-K** | The number of most-similar results returned from a vector search (default: 5 in this system

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:14 PM EST.*
