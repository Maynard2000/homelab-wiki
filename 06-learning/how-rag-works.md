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
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` | `.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded. All collected text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync with Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New/changed files** — hash differs from cache → queued for indexing.
2. **Deleted files** — key present in previous cache but absent from current scan → deleted from Qdrant via `_delete_doc_points()`.
3. **Unchanged files** — hash matches → skipped entirely.

A `reset=True` flag forces a full rebuild: the Qdrant collection is dropped and recreated.

### Server-Side Chunking & Embedding

`server.py` runs as a FastAPI app titled "Raphael RAG Sidecar (Orin Nano)". Key parameters:

| Setting | Value |
|---------|-------|
| Collection name | `homelab_knowledge` |
| Embedding model | `BAAI/bge-small-en-v1.5` |
| Vector dimensions | 384 |
| Distance metric | Cosine |
| Chunk size | 900 characters |
| Chunk overlap | 140 characters |
| FastEmbed cache path | `/opt/raphael-rag/cache` |

The `chunk_markdown()` function splits on double-newlines, merges short blocks and headings with their following content, then packs blocks into ~900-char chunks. Blocks exceeding the size limit are split with 140-char overlap to preserve context at boundaries.

Each chunk is embedded with a prefix: `[{source}/{path}]\n{chunk_text}`. The BGE query prefix (`"Represent this sentence for searching relevant passages: "`) is applied at search time to align query and document embeddings in the same semantic space.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Returns status, model name, point count |
| `/index` | POST | Accepts `docs` list + optional `reset` flag |
| `/search` | POST | Accepts `query` string + `limit` (default 5) |

### Capability Gate Integration

The `capability_gate.py` module ensures `rag_search` is always included in the matched tools list (it's part of `CORE_GROUNDING_TOOLS`). This means every Raphael interaction automatically has RAG available for grounding — it's never gated behind explicit user intent.

## 3. Deployment & Wiring

### Ports & Network

- **Qdrant** listens on `localhost:6333` on `orin-nano` (not exposed externally).
- **FastAPI server** (`server.py`) binds to a port on `orin-nano` and is reachable via `RAG_URL` configured in `config.py`.
- The sync client (`sync_rag.py`) resolves the RAG node label by cross-referencing `RAG_URL` against `lab-runner/inventory.json`.

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deployment to `orin-nano`, importing Qdrant client components (`PointStruct`, `VectorParams`) and setting `FASTEMBED_CACHE_PATH` as an environment variable. This ensures the embedding model cache persists across restarts at `/opt/raphael-rag/cache`.

### Operational Flow

1. **Initial setup**: Deploy `server.py` + Qdrant on `orin-nano` via Ansible.
2. **First index**: Run `sync_rag.py` with `reset=True` to build the full index.
3. **Periodic updates**: Run `sync_rag.py` normally — only changed/new/deleted docs are processed.
4. **Query time**: Raphael's `rag_search` tool calls `POST /search` on the sidecar, receives top-K chunks, and injects them into the LLM context window.

### File Locations

| Component | Path |
|-----------|------|
| Sync client | `homelab-iac` repo (tool module) |
| Server | Deployed to `orin-nano` |
| Hash cache | `~/.cache/raphael_rag_hashes.json` |
| Embed cache | `/opt/raphael-rag/cache` |
| Wiki repo | `/opt/otterwiki/app-data/repository` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before generating an answer, grounding the LLM in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BGE** | BAAI General Embeddings — a family of embedding models by Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors. |
| **Cosine similarity** | A measure of similarity between two vectors (0 to 1); used here to rank chunks by relevance to a query. |
| **Sidecar** | A secondary

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:12 PM EST.*
