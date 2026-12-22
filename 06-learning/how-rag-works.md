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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from wherever the agent runs.

## 2. Configuration & Components

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Method | Path |
|--------|--------|------|
| `homelab-iac` | Local rglob | `~/homelab-iac` |
| `lab-runner` | Local rglob | `~/lab-runner` |
| `otterwiki` | SSH to wiki host | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are excluded by name. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

The sync is **incremental by default**. A SHA-256 digest (first 16 chars) of each document's text is stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs:

- **New or changed files** → queued for indexing
- **Unchanged files** → skipped entirely
- **Deleted files** → stale keys detected, deletion points sent to server

Passing `reset=True` forces a full rebuild (collection deleted and recreated).

### Server-Side Chunking (`chunk_markdown`)

The server splits documents into chunks of **900 characters** with **140-character overlap**. The algorithm:

1. Split on double-newline boundaries into blocks
2. Merge short blocks (<90 chars) or headings with the next block
3. Pack blocks into chunks up to 900 chars
4. Oversized blocks are split with sliding-window overlap

Each chunk is embedded with a source-path prefix (`[source/path]\n{chunk}`) to give the embedding model document context.

### Embedding Model & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Cache path | `/opt/raphael-rag/cache` |
| Vector DB | Qdrant on `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |

Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent. Payloads store `source`, `path`, `chunk` index, normalized `hash`, and the raw `text`.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + rebuild) |
| `/search` | POST | Cosine similarity search, returns top-K |

The `/index` endpoint accepts a `reset` flag. When false, it deletes existing points for each `(source, path)` pair before upserting new chunks — ensuring no stale fragments survive.

## 3. Deployment & Wiring

### Ports & Networking

- **Qdrant**: `localhost:6333` on `orin-nano` (not exposed externally)
- **FastAPI server**: Runs on `orin-nano`, URL configured via `RAG_URL` in `config.py`
- **Wiki SSH**: `sync_rag.py` SSHes to `WIKI_HOST` to collect OtterWiki markdown files

### Process Layout

The server (`server.py`) is a FastAPI app started on `orin-nano`. It initializes the embedding model at startup and ensures the Qdrant collection exists. The sync client (`sync_rag.py`) is invoked as a Raphael tool — it runs on the control node, collects documents, computes diffs against the hash cache, and POSTs only changed documents to the server.

### Integration with Raphael Agent

RAG search is a **core grounding tool** in the capability gate (`capability_gate.py`). The function `evaluate_capability_gate` always includes `rag_search` in the matched tools list, ensuring every user query gets RAG context before the LLM responds. This means RAG is not opt-in — it's **always-on grounding**.

The tool registry exposes `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Playbook Deployment

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG stack to `orin-nano`, importing `QdrantClient`, `PointStruct`, and `VectorParams` for collection setup. The `FASTEMBED_CACHE_PATH` environment variable is set to ensure model weights persist across restarts.

### Operational Notes

- **Idempotent indexing**: Re-running sync with no changes is a no-op (hash cache prevents re-indexing)
- **Secret safety**: `redact_text()` strips credentials before any document enters the vector store
- **Node labeling**: `_rag_node_label()` resolves the RAG URL hostname to a friendly `hostname (IP)` label using `lab-runner/inventory.json`
- **Error resilience**: All file reads and [SSH](/glossary#ssh) calls are wrapped in try/except — a single bad file won't break the sync

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **FastAPI** | A Python web framework used to build the RAG server's HTTP API |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **Cosine Similarity** | A metric measuring how

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:28 AM EST.*
