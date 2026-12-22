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

For source code specifically, standard RAG (chunking by token count or paragraph breaks) is insufficient. The homelab's code-audit pipeline uses **AST-boundary chunking** with a dual-index strategy:

- **Vector Index:** Each [AST](/06-learning/how-rag-works) chunk is embedded using a code-trained model and stored in [Qdrant](/06-learning/how-rag-works). Payload includes file path, function name, and dependency metadata.
- **Structural Index:** A directed graph where edges represent "calls", "imports", "inherits", "references" — stored as adjacency lists alongside vectors.

This dual approach prevents pure vector search from returning semantically similar but structurally irrelevant results (e.g., matching a comment instead of the actual call site).

## 2. Configuration & Components

### Key Files & Services

| Component | Role |
|-----------|------|
| `sync_rag.py` | Client-side collector & indexer |
| `server.py` | FastAPI server on `orin-nano` |
| `Qdrant` | Vector store (`localhost:6333`) |
| `FastEmbed` | Embedding model runtime |

### sync_rag.py — The Index Client

This script runs on the control node and handles three document sources:

- **`homelab-iac`** — collected from `~/homelab-iac` (local filesystem)
- **`lab-runner`** — collected from `~/lab-runner` (local filesystem)
- **`OtterWiki`** — collected via SSH from `WIKI_HOST` at `/opt/otterwiki/app-data/repository`

**Filtering rules:**
- Allowed extensions: `.md`, `.yaml`, `.yml`, `.py`
- Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- Explicitly excluded files: `inventory.json`, `static/sw.js`

**Incremental sync logic:**
1. Each document is hashed with [SHA-256](/06-learning/how-rag-works) (first 16 hex chars)
2. Hashes are cached in `~/.cache/raphael_rag_hashes.json`
3. Only documents whose hash changed (or all docs on `--reset`) are sent to the server
4. Stale documents (keys present in previous cache but absent from current collection) are deleted

All text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### server.py — The RAG Sidecar

Runs on `orin-nano` as a FastAPI application. Key configuration:

| Setting | Value |
|---------|-------|
| Collection | `homelab_knowledge` |
| Model | `BAAI/bge-small-en-v1.5` |
| Vector size | 384 dimensions |
| Distance metric | Cosine similarity |
| Embed cache path | `/opt/raphael-rag/cache` |

**Chunking strategy (`chunk_markdown`):**
- Default chunk size: **900 characters**
- Overlap: **140 characters**
- Splits on double-newline boundaries
- Merges short blocks (<90 chars) and headings with following content
- Oversized blocks are split with the configured overlap

**Query prefix:** BGE models require a specific prefix for search queries: `"Represent this sentence for searching relevant passages: "` — this is applied automatically during search.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert documents (supports reset) |
| `/search` | POST | Cosine similarity search |

The `/index` endpoint accepts a `reset` flag that drops and recreates the entire collection. Without reset, it deletes existing points for each `(source, path)` pair before upserting new chunks — ensuring no stale fragments persist.

## 3. Deployment & Wiring

### Ports & Network

- **Qdrant** listens on `localhost:6333` (gRPC/HTTP) on `orin-nano`
- **FastAPI server** binds to a port on `orin-nano`, exposed via `RAG_URL` configured in `config.py`
- The control node reaches the server over the lab network using the URL from `RAG_URL`

### Node Identification

The `_rag_node_label()` function resolves the RAG host's human-readable name by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`, mapping IP addresses to hostnames for logging and display.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means **every query automatically includes RAG search** among the tools available to the agent — it's not opt-in. The agent retrieves relevant chunks before generating a response, ensuring grounded answers.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (typically via Docker or systemd)
2. **server.py** is deployed to `/opt/raphael-rag/` with the FastEmbed cache at `/opt/raphael-rag/cache`
3. **sync_rag.py** runs from the control node's Raphael tool registry — invoked as the `sync_rag` tool with optional `reset=True` for full rebuilds
4. The migration playbook `migrate-tier0-to-orin-nano.yml` handles initial setup including Qdrant client dependencies (`qdrant_client`, `PointStruct`, `VectorParams`)

### Operational Notes

- The hash cache at `~/.cache/raphael_rag_hashes.json` enables fast incremental syncs — only changed files are re-embedded
- Wiki content is fetched via SSH (`run_ssh`) with a 12-second timeout, keeping sync responsive even if the wiki host is slow
- Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents before prompting an LLM, grounding its answers in real data |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:37 PM EST.*
