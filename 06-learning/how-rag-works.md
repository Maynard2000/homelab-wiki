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

### Why Not Just Feed Everything to the LLM?

Context windows are finite and expensive. RAG retrieves only the **top-K most relevant chunks** (default 5), keeping prompts lean and answers grounded. The `capability_gate.py` module ensures `rag_search` is always included in the tool set Raphael can invoke — it's listed in `CORE_GROUNDING_TOOLS` and auto-appended to every capability evaluation.

## 2. Configuration & Components

### Key Hosts & Services

| Host | Role |
|------|------|
| `orin-nano` | RAG server + Qdrant vector DB |
| Control node | Runs `sync_rag.py` client |

### Embedding Model

The server uses **BAAI/bge-small-en-v1.5** via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix is prepended at search time:

> `"Represent this sentence for searching relevant passages: "`

This is a BGE-specific convention that improves retrieval quality by signaling the model to encode the input as a search query rather than a document.

### Chunking Strategy

The `chunk_markdown()` function in `server.py` splits documents into **~900-character chunks** with **140-character overlap**. It uses a paragraph-aware approach:

1. Split on double-newline boundaries
2. Merge short blocks (<90 chars), headings, and `---` separators into the preceding block
3. Pack blocks into chunks up to 900 chars
4. For oversized blocks, slide a window with overlap

Each chunk is stored with a **normalized SHA-256 hash** (whitespace-collapsed) for deduplication.

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Method | Allowed Extensions |
|--------|--------|--------------------|
| `homelab-iac` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` | `.md` only |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync & Deletion Detection

A **hash cache** (`~/.cache/raphael_rag_hashes.json`) tracks SHA-256 digests per document key. On each sync run:

- **New or changed files** (hash mismatch) → indexed
- **Deleted files** (key in previous hashes but not in current collection) → removed from Qdrant via `FilterSelector`
- **Unchanged files** → skipped entirely

A `reset=True` flag wipes the entire collection and re-indexes everything.

### Qdrant Collection Schema

The collection `homelab_knowledge` stores points with:

- **Vector**: 384-dim, cosine distance
- **Payload fields**: `source`, `path`, `chunk` (index), `hash`, `text`
- **Point ID**: MD5 of `"{source}:{path}:{chunk_index}"`

## 3. Deployment & Wiring

### Server Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert documents (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K |

The server runs as a **FastAPI** app titled *"Raphael RAG Sidecar (Orin Nano)"*. Qdrant is accessed at `http://localhost:6333` — both services run on the same Orin Nano device.

### FastEmbed Cache

The embedding model cache is pinned to `/opt/raphael-rag/cache` via the `FASTEMBED_CACHE_PATH` environment variable, ensuring models persist across restarts and don't re-download.

### Sync Client Workflow

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It:

1. Collects docs from all three sources
2. Compares hashes against the local cache
3. POSTs changed/new docs to `{RAG_URL}/index`
4. Detects and removes stale entries
5. Updates the hash cache file

The `RAG_URL` and `WIKI_HOST` are imported from `config.py`, keeping deployment-specific values out of the tool code.

### Integration with Raphael's Tool System

The `capability_gate.py` module guarantees `rag_search` is always available. When a user asks a question, the gate evaluates the prompt, matches relevant tools, and **always appends core grounding tools** — including `rag_search` and `wiki_search` — to the matched set. This means Raphael can always fall back to RAG retrieval regardless of how the query is phrased.

### AST-Aware Chunking (Advanced Pattern)

For source code files, a more sophisticated pattern exists: **AST-boundary chunking**. Instead of splitting by character count, code is chunked at function/class/block boundaries, preserving parent-child relationships. This enables a **dual-index** approach:

- **Vector index**: semantic embeddings for similarity search
- **Structural index**: dependency graph (calls, imports, inherits) for targeted retrieval

This is particularly useful for code audit workflows where you need to find not just semantically similar code, but structurally related code (e.g., "what else calls this function?").

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used to split source files at logical boundaries |
| **API** | Application Programming Interface — the HTTP endpoints (`/index`, `/search`) that clients

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:06 AM EST.*
