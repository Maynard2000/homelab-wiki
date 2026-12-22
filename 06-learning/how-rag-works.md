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

### Document Sources

| Source | Location | Method |
|--------|----------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem scan |
| `lab-runner` | `~/lab-runner` | Local filesystem scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are explicitly excluded.

### Chunking Strategy (`chunk_markdown`)

The server splits documents into **~900-character chunks** with **140-character overlap**. The algorithm:

1. Split on double-newline boundaries into blocks
2. Merge short blocks (<90 chars) and headings with the next block
3. Pack blocks into chunks up to 900 chars
4. If a single block exceeds 900 chars, slide a window with 140-char overlap

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model

| Setting | Value |
|---------|-------|
| Model | `BAAI/bge-small-en-v1.5` |
| Dimensions | 384 |
| Distance | Cosine similarity |
| Cache path | `/opt/raphael-rag/cache` |
| Query prefix | `"Represent this sentence for searching relevant passages: "` |

The model runs locally via [FastEmbed](/06-learning/how-rag-works) — no external [API](/glossary#api) calls.

### Incremental Sync (`sync_rag.py`)

The sync client uses **SHA-256 content hashing** to detect changes:

- **Hash cache** stored at `~/.cache/raphael_rag_hashes.json`
- On each run, it computes a 16-char hex digest per document
- Only documents whose digest changed (or are new) are sent to `/index`
- **Stale document detection**: keys present in the old hash cache but absent from the current scan are deleted from Qdrant via `_delete_doc_points`
- A `--reset` flag wipes the entire collection and re-indexes everything

### Server API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, returns top-K |

The `/index` endpoint accepts a JSON body with a `docs` array (each item has `source`, `path`, `text`) and an optional `reset` boolean. Before upserting, it deletes existing points for that source/path to avoid duplicates.

### Role in the Agent Pipeline

In `capability_gate.py`, `rag_search` is listed as a **core grounding tool** — it's always included in the matched tools list regardless of user intent. This ensures every response is grounded in retrieved context rather than relying solely on the LLM's parametric memory.

## 3. Deployment & Wiring

### Ports & Networking

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `orin-nano` | 6333 | HTTP |
| RAG server | `orin-nano` | (FastAPI default) | HTTP |

The server connects to Qdrant via `http://localhost:6333` — both run on the same device. The sync client reaches the server via the `RAG_URL` config variable, which resolves to `orin-nano`'s network address.

### Node Resolution

The `_rag_node_label()` function in `sync_rag.py` resolves the RAG URL hostname against `~/lab-runner/inventory.json` to produce a human-readable label like `orin-nano (192.168.x.x)`. This is used for logging and status reporting.

### Wiki Document Collection

Wiki docs are fetched via SSH (`run_ssh`) to `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files. Results are returned as JSON, parsed client-side, and redacted before indexing. Timeout is 12 seconds with a 4-second connect timeout.

### Deployment Steps

1. **Qdrant**: Run as a service on `orin-nano`, listening on port 6333
2. **FastEmbed cache**: Pre-populate `/opt/raphael-rag/cache` with the `bge-small-en-v1.5` model to avoid download at runtime
3. **server.py**: Deploy on `orin-nano`, started as a systemd service (FastAPI/uvicorn)
4. **sync_rag.py**: Runs on the control node, invoked by the Raphael agent or via cron/periodic review
5. **Playbook**: `migrate-tier0-to-orin-nano.yml` in `homelab-iac` handles Qdrant client setup and environment configuration on the Orin Nano

### Redaction

All document text passes through `redact_text()` before indexing — secrets, tokens, and credentials are stripped. This ensures the vector store never contains sensitive data even if the underlying files do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **FastEmbed** | A lightweight Python library for running embedding models locally without external APIs |
| **Cosine Similarity** | A measure of similarity between two vectors (0–1 range), used to rank retrieved chunks by relevance |
| **SHA-256** | A cryptographic hash function used here to detect file

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:38 AM EST.*
