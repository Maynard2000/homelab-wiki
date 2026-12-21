# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation (RAG) solves a fundamental LLM limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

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
        │                              │
  User Query ──► POST /search ──► cosine similarity
        │                              │
        ▼                              ▼
  Top-K chunks injected into LLM prompt
```

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere.

### Why Not Just Fine-Tune?

Fine-tuning bakes knowledge into weights permanently — expensive, slow to update, and prone to hallucination on stale data. RAG keeps knowledge **external and refreshable**. When a wiki page changes, the next sync picks it up. No retraining needed.

---

## 2. Configuration & Components

### Core Components

| Component | Role |
|-----------|------|
| `sync_rag.py` | Client-side collector & sync orchestrator |
| `server.py` | FastAPI sidecar on `orin-nano` |
| Qdrant | Vector database (port 6333) |
| FastEmbed | Embedding model runtime |
| `BAAI/bge-small-en-v1.5` | 384-dim embedding model |

### Document Collection (`sync_rag.py`)

The sync tool gathers documents from three sources:

- **`homelab-iac`** — Infrastructure-as-code repo (YAML, Python, Markdown)
- **`lab-runner`** — Automation scripts and inventory
- **OtterWiki** — Wiki pages fetched via SSH from `WIKI_HOST`

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `qdrant_storage` are skipped. Each document is **redacted** (secrets stripped) before indexing.

### Incremental Sync via Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run:

1. Compute a 16-char digest of every document's text
2. Compare against previous hashes
3. Only send **changed or new** documents to the server
4. Detect and delete **stale** entries (files removed since last sync)

This avoids re-embedding the entire corpus on every run — critical when the wiki has hundreds of pages.

### Chunking Strategy (`server.py`)

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap:

- Splits on double-newline boundaries (paragraph breaks)
- Merges short blocks (<90 chars) and headings with their following content
- Applies sliding-window overlap for blocks exceeding chunk size

Each chunk is prefixed with `[source/path]` metadata before embedding, giving the model provenance context.

### Embedding & Storage

The server uses **FastEmbed** with the `BAAI/bge-small-en-v1.5` model (384 dimensions, cosine distance). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries per BGE convention.

Points are stored in Qdrant collection `homelab_knowledge` with payload fields: `source`, `path`, `chunk`, `hash`, and `text`.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset documents |
| `/search` | POST | Query top-K relevant chunks |

---

## 3. Deployment & Wiring

### Network Topology

The RAG sidecar runs on `orin-nano` with Qdrant bound to `localhost:6333`. The FastAPI server exposes its own port (configured via `RAG_URL` in `config.py`). The control node reaches it over the lab network.

### Service Dependencies

```
orin-nano
├── qdrant-server (port 6333, localhost only)
└── raphael-rag (FastAPI, port varies)
    └── depends on: qdrant-server
```

### Sync Execution

`sync_rag.py` is invoked as a tool by the Raphael agent. It can run in two modes:

- **Incremental** (default): Only changed docs are re-indexed
- **Full reset** (`reset=True`): Deletes the entire collection and re-indexes everything

The sync collects docs locally, then POSTs them to `{RAG_URL}/index`. Wiki docs are fetched via SSH (`run_ssh`) to `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository`.

### Integration with Capability Gate

The `capability_gate.py` module determines when RAG search is needed. When a user asks about lessons, incidents, OOM events, or root causes, the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search`. This prevents unnecessary retrieval calls for pure reasoning questions.

### Playbook Deployment

The Ansible playbook `migrate-tier0-to-orin-nano.yml` provisions Qdrant on `orin-nano`, installing the Python client libraries (`qdrant-client`, `fastembed`) and configuring the service. The `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache` to persist model weights across restarts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a pattern where relevant documents are fetched at query time and injected into an LLM prompt, grounding answers in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Qwen) that generates text responses |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models from Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors; 0 = identical, 1 = orthogonal |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints |
| **Sidecar** | A companion service running alongside

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:21 AM EST.*
