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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere in the lab.

## 2. Configuration & Components

### Document Sources

| Source | Location | Collected By |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `_collect_repo_docs()` |
| `lab-runner` | `~/lab-runner` | `_collect_repo_docs()` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | `_collect_wiki_docs()` via SSH |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing **384-dimensional** vectors. The model cache lives at `/opt/raphael-rag/cache`. For search queries, a special prefix is prepended:

> `"Represent this sentence for searching relevant passages: "`

This is the standard [BGE](/06-learning/how-rag-works) query-side prefix that improves retrieval quality.

### Chunking Strategy

The `chunk_markdown()` function splits documents into **~900-character chunks** with **140-character overlap**. It uses a smart block-merging approach:

- Splits on double-newline boundaries (paragraph breaks)
- Merges short blocks (<90 chars), headings, and horizontal rules into the next block
- For oversized blocks, applies a sliding window with overlap

Each chunk is embedded with its source metadata prepended: `"[source/path]\n{chunk_text}"`.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` and uses **cosine distance**. Each point stores:

| Field | Purpose |
|---|---|
| `source` | Repo name (e.g., `homelab-iac`) |
| `path` | Relative file path |
| `chunk` | Chunk index within file |
| `hash` | SHA-256 of normalized text |
| `text` | Raw chunk content |

### Incremental Sync & Dedup

`sync_rag.py` maintains a **hash cache** at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a SHA-256 digest (first 16 hex chars) of each document's text
2. Compares against cached hashes — only changed/new docs are sent to `/index`
3. Detects **deleted files** by diffing old vs. new key sets and sends delete requests
4. Supports a `--reset` flag for full re-index (drops and recreates the collection)

On the server side, before upserting a document, `_delete_doc_points()` removes any existing points for that `source`+`path` pair, preventing stale chunks from accumulating.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset collection) |
| `/search` | POST | Cosine similarity search, returns top-K |

The server is a **FastAPI** app titled *"Raphael RAG Sidecar (Orin Nano)"*. The sync client connects via `RAG_URL` from `config.py`, which resolves to the `orin-nano` host.

### Wiki Collection via SSH

Wiki documents aren't on the control node's filesystem. Instead, `_collect_wiki_docs()` runs an **SSH command** against `WIKI_HOST` to read all `.md` files from `/opt/otterwiki/app-data/repository`, returning them as JSON. This keeps the wiki's git repository untouched while pulling content for indexing.

### Integration with Raphael Agent

The RAG search is invoked through the `rag_search` tool in the Raphael tool registry. The `capability_gate.py` module routes user prompts to RAG when it detects keywords like *"lesson"*, *"incident"*, *"root cause"*, or *"OOM"* — classifying them as `ACTION_AVAILABLE` with `rag_search` as a matched tool. This ensures the LLM gets grounded context before attempting to answer operational questions.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (port 6333)
2. **`server.py`** is deployed to `orin-nano` with FastEmbed cache at `/opt/raphael-rag/cache`
3. **`sync_rag.py`** runs from the control node (where `homelab-iac` and `lab-runner` repos live)
4. First run should use `--reset` to build the full index; subsequent runs are incremental

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM a question, so the answer is grounded in real data rather than just training weights. |
| **LLM** | Large Language Model — the AI model (like GPT or Qwen) that generates text responses. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for semantic chunking in code-aware RAG pipelines. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU or external API. |
| **Qdrant** | An open-source vector database that stores embeddings and performs fast similarity searches. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors — smaller distance means more similar content. |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints. |
| **Sidecar** | An architectural pattern where a helper service runs alongside the main application, providing supplementary capability (here, knowledge retrieval). |
| **Top-K** | The number of most-similar results returned from a vector search (default 5 in this system). |
| **Overlap** | When chunking, repeating a small portion of the previous chunk at the start of

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:25 PM EST.*
