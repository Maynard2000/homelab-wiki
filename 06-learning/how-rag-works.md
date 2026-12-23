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

### Advanced Pattern: Graph-Augmented Code RAG

For source code specifically, standard token-count chunking is insufficient. The homelab's code-audit pipeline uses **[AST](/06-learning/how-rag-works) (Abstract Syntax Tree) boundary chunking** with a dual-index strategy:

| Index Type | Purpose | Storage |
|---|---|---|
| Vector index | Semantic similarity search | Qdrant embeddings |
| Structural index | Dependency graph traversal | Adjacency lists |

This dual approach prevents the common failure where vector search returns semantically similar but structurally irrelevant results (e.g., matching a comment instead of the actual call site).

## 2. Configuration & Components

### Server-Side (`server.py` on `orin-nano`)

| Component | Detail |
|---|---|
| Framework | FastAPI (title: "Raphael RAG Sidecar") |
| Embedding model | `BAAI/bge-small-en-v1.5` via FastEmbed |
| Vector DB | Qdrant at `localhost:6333` |
| Collection | `homelab_knowledge` (384-dim, cosine) |
| Cache path | `/opt/raphael-rag/cache` |

The server exposes three endpoints:

- **`GET /health`** — returns status, model name, and point count
- **`POST /index`** — accepts a list of `DocItem` objects (source, path, text), chunks them, embeds, and upserts into Qdrant
- **`POST /search`** — accepts a query string and limit, returns top-K chunks by cosine similarity

The `chunk_markdown()` function splits documents at paragraph boundaries (double newlines), keeping chunks under **900 characters** with **140-character overlap**. Short blocks (<90 chars) and headings are merged with the following block to preserve context.

### Client-Side (`sync_rag.py` on control node)

The sync tool collects documents from three sources:

| Source | Method | Path |
|---|---|---|
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` | Remote |

**Filtering rules:**
- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- Explicitly excluded files: `inventory.json`, `static/sw.js`

All text passes through `redact_text()` before indexing to strip secrets.

**Incremental sync logic:** Each document is SHA-256 hashed (first 16 chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only changed or new documents are sent to the server. Deleted files (present in cache but not on disk) are explicitly removed from Qdrant via filtered deletes.

### Integration with Raphael Agent

The `capability_gate.py` module ensures `rag_search` is always included in the tool set available to the agent — it's listed in `CORE_GROUNDING_TOOLS` alongside `read_inventory`, `read_file`, `grep_repo`, and `wiki_search`. This guarantees every query gets grounded context.

## 3. Deployment & Wiring

### Ports & Network

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| FastAPI server | Configured via `RAG_URL` | orin-nano |

The server connects to Qdrant via `http://localhost:6333`, keeping vector traffic off the network. The sync client reaches the server via the `RAG_URL` config variable (imported from `config.py`).

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (port 6333)
2. **FastEmbed cache** is pre-populated at `/opt/raphael-rag/cache` to avoid downloading the model on first request
3. **`server.py`** starts as a FastAPI app — `ensure_collection()` runs at import time, creating the `homelab_knowledge` collection if it doesn't exist
4. **`sync_rag.py`** is invoked by the Raphael agent as a tool (tool name: `sync_rag`). It can run in two modes:
   - **Incremental** (default): only indexes changed files
   - **Full reset** (`reset=True`): deletes the entire collection and re-indexes everything

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG server to `orin-nano`, importing `PointStruct` and `VectorParams` for collection setup.

### Query Flow (End-to-End)

1. User asks a question → Raphael agent invokes `rag_search`
2. Agent sends query to `POST /search` on `orin-nano`
3. Server embeds query with BGE query prefix (`"Represent this sentence for searching relevant passages: "`)
4. [Qdrant](/06-learning/how-rag-works) returns top-K chunks by cosine similarity
5. Chunks are injected into the LLM prompt as grounded context
6. Agent answers using retrieved facts only

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — technique that retrieves relevant documents before generating an answer |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — tree representation of code structure used for smart chunking |
| **FastAPI** | Python web framework used to serve the RAG search/index API |
| **FastEmbed** | Lightweight Python library for running embedding models locally |
| **Qdrant** | Open-source vector database that stores embeddings and performs similarity search |
| **Cosine similarity** | Metric measuring how similar two vectors are (0–1 scale, 1 = identical) |
| **Embedding** | Numerical vector representation of text that captures semantic meaning |
| **Chunk** | A segment

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:34 PM EST.*
