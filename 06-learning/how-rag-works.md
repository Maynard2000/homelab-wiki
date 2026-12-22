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

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Method | Filter |
|--------|--------|--------|
| `homelab-iac` | Local `rglob("*")` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local `rglob("*")` | Same extensions |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` only |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Specific files like `inventory.json` and `static/sw.js` are also excluded. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync with Hash Cache

The sync client maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character digest of each document's text
2. Compares against the previous run's cache
3. Only sends **changed or new** documents to the server
4. Detects **deleted** files (keys present in old cache but absent in new) and issues delete requests

A `--reset` flag forces a full re-index, wiping the collection first.

### Server-Side Chunking (`chunk_markdown`)

The FastAPI server (`server.py`) chunks documents before embedding:

- **Block splitting:** Splits on double-newlines, then merges short blocks (<90 chars) or blocks following headings/thematic breaks into the next block
- **Size target:** 900 characters per chunk with 140-character overlap
- **Oversized blocks:** Sliding window with `step = size - overlap`

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding & Vector Store

| Component | Detail |
|-----------|--------|
| Model | `BAAI/bge-small-en-v1.5` (384-dim) |
| Embedding lib | FastEmbed (CPU-optimized ONNX) |
| Cache path | `/opt/raphael-rag/cache` |
| Vector DB | Qdrant at `localhost:6333` |
| Collection | `homelab_knowledge` |
| Distance | Cosine similarity |

The BGE model uses a query prefix (`"Represent this sentence for searching relevant passages: "`) during search to improve retrieval quality — a standard technique for asymmetric retrieval tasks.

### Point Structure

Each indexed chunk becomes a [Qdrant](/06-learning/how-rag-works) point with:

- **ID:** MD5 of `source:path:chunk_index`
- **Vector:** 384-float embedding
- **Payload:** `source`, `path`, `chunk` (index), `hash` (normalized text digest), `text` (raw chunk)

The normalized hash (whitespace-collapsed [SHA-256](/06-learning/how-rag-works)) enables deduplication across chunk boundaries.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |

The server listens on `orin-nano`'s network interface. Qdrant binds to `localhost:6333` — only the RAG server communicates with it directly.

### API Contracts

**Index request:**
```json
{
  "docs": [{"source": "homelab-iac", "path": "README.md", "text": "..."}],
  "reset": false
}
```

**Search request:**
```json
{"query": "how to configure wireguard", "limit": 5}
```

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means **every prompt** automatically includes `rag_search` in the matched tools list, ensuring the agent always has access to grounded knowledge retrieval — even if the user's query doesn't explicitly mention documentation.

The sync tool is registered as `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Configuration Dependencies

- `RAG_URL` — imported from `config.py`, points to the FastAPI server on `orin-nano`
- `WIKI_HOST` — SSH target for OtterWiki document collection
- `lab-runner/inventory.json` — used by `_rag_node_label()` to resolve human-readable node names

### Operational Notes

- The server auto-creates the collection on startup if it doesn't exist
- Before upserting non-reset documents, the server deletes existing points for that `source`+`path` pair to avoid stale chunks
- The hash cache on the client side prevents redundant network transfers — typical incremental syncs only send changed files
- [FastEmbed](/06-learning/how-rag-works) runs on CPU with [ONNX](/glossary#onnx) Runtime, making it suitable for the Orin Nano's ARM architecture without [GPU](/glossary#gpu) dependencies

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents at query time and injects them into an LLM prompt to ground responses in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **SHA-256** | Secure Hash Algorithm (256-bit) — cryptographic hash used here for change detection, not security |
| **MD5** | Message Digest 5 — fast hash used for generating stable point IDs in Qdrant |
| **FastEmbed** | A lightweight Python library for generating text embeddings using ONNX-optimized models on CPU |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings |
| **Cosine Similarity** | A

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:07 AM EST.*
