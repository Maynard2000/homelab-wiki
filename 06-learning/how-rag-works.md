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

### Why Not Just One Big Prompt?

You *could* stuff every file into a single prompt, but context windows are finite and expensive. RAG retrieves only the **top-K most relevant chunks**, keeping prompts lean and responses fast. The trade-off is that retrieval quality depends on chunking strategy and embedding model accuracy.

## 2. Configuration & Components

### Document Sources

| Source | Location | Collected By |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `_collect_repo_docs()` |
| `lab-runner` | `~/lab-runner` | `_collect_repo_docs()` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | `_collect_wiki_docs()` via SSH |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Embedding Model

The server uses **FastEmbed** with model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. The model cache lives at `/opt/raphael-rag/cache`. For search queries, a special prefix is prepended:

> `"Represent this sentence for searching relevant passages: "`

This is the standard BGE query-side instruction that improves retrieval precision.

### Chunking Strategy

The `chunk_markdown()` function splits documents into chunks of **900 characters** with **140 characters of overlap**. It uses paragraph boundaries (`\n{2,}`) as split points, then merges short blocks (under 90 chars), headings, and horizontal rules into the preceding block. Oversized blocks are split with the configured step size. This preserves semantic coherence better than naive fixed-width splitting.

### Vector Store

Qdrant runs on `localhost:6333` on `orin-nano`. The collection is named `homelab_knowledge` and uses **cosine distance**. Each point stores:

| Field | Purpose |
|---|---|
| `source` | Which repo or wiki |
| `path` | Relative file path |
| `chunk` | Chunk index within file |
| `hash` | SHA-256 of normalized text |
| `text` | The raw chunk content |

### Incremental Sync & Dedup

`sync_rag.py` maintains a hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a SHA-256 digest (first 16 hex chars) of each document's text.
2. Compares against the previous cache — only changed or new files are sent to `/index`.
3. Detects **deleted files** by diffing old vs. new key sets and issues delete requests.
4. A `--reset` flag wipes the entire collection and re-indexes everything.

On the server side, `_delete_doc_points()` removes stale points by `source` + `path` filter before upserting, preventing duplicates.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + rebuild) |
| `/search` | POST | Cosine similarity search, top-K |

The `/search` endpoint accepts a `query` string and optional `limit` (default 5). It prepends the BGE query prefix, embeds the query, and returns the most similar chunks from Qdrant.

## 3. Deployment & Wiring

### Ports & Networking

| Service | Host | Port |
|---|---|---|
| Qdrant | `orin-nano` | 6333 |
| RAG server (FastAPI) | `orin-nano` | Configured via `RAG_URL` |

The FastAPI server connects to Qdrant via `http://localhost:6333` — no external exposure needed. The sync client reaches the server over the network using the `RAG_URL` from `config.py`.

### Playbook Integration

The migration playbook `migrate-tier0-to-orin-nano.yml` provisions Qdrant on `orin-nano`, installing the `qdrant-client` Python package and setting up `FASTEMBED_CACHE_PATH`. This ensures the vector store and embedding model are ready before the RAG server starts.

### Wiki Collection via SSH

Wiki documents are not stored locally. Instead, `_collect_wiki_docs()` runs an SSH command against `WIKI_HOST` to read all `.md` files from `/opt/otterwiki/app-data/repository`, returning them as JSON. This keeps the wiki as the single source of truth while still making it searchable.

### Capability Gate Integration

The `capability_gate.py` module determines when RAG should be invoked. If `rag_search` is registered and the user's prompt contains keywords like "lesson", "OOM", "incident", or "root cause", the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search`, `read_file`, and `grep_repo`. This prevents unnecessary RAG calls for purely conceptual questions.

### Typical Workflow

1. **Edit a file** in `homelab-iac` or the wiki.
2. **Run `sync_rag.py`** (manually or via cron/playbook) — only changed files are hashed and sent.
3. **Server chunks, embeds, and upserts** into Qdrant.
4. **Raphael agent** calls `/search` with the user's question.
5. **Top-K chunks** are injected into the LLM prompt as grounded context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt so the model has current, grounded context. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Qwen) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:57 AM EST.*
