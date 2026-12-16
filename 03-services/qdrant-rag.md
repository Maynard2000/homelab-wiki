# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag  │────▶│  Qdrant DB     │   │
│  │  :8002        │     │  :6333         │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                  │
└──────────┼─────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a special prefix is prepended:

> `Represent this sentence for searching relevant passages: `

This is the standard BGE query-side prefix that improves retrieval quality.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup via `ensure_collection()`. Its vector configuration:

| Setting | Value |
|---|---|
| Dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. On reset, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic similarity queries against the indexed vectors.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental hashing**: Each document is SHA-256 hashed (first 16 hex chars). Only documents whose hash changed since the last run are sent to `/index`. Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH (`run_ssh`) from `wiki.home`, reading all `.md` files under `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Documents that existed in the previous hash cache but are no longer present in the source repos are tracked for deletion from the Qdrant collection.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable on the homelab network.

### Ansible Playbooks

Two playbooks handle deployment to the Orin host:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to Orin. This is the primary deployment playbook.
- **`migrate-tier0-to-orin-nano.yml`** — Contains raphael-rag configuration as part of a broader migration playbook. Uses templated variables (`{{ rag_root }}`, `{{ qdrant_port }}`) for flexibility.

Both playbooks inline the server.py content and configure the Qdrant client connection URL dynamically.

### Runtime Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model file**: `BAAI/bge-small-en-v1.5` (auto-downloaded by fastembed on first run, cached at `/opt/raphael-rag/cache`)
- **Qdrant server**: Must be running on localhost:6333 before raphael-rag starts

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collects docs from repos + wiki
2. Documents are hashed, compared against cache, and only diffs are sent
3. POST to `http://agx-orin.home:8002/index` with changed documents
4. raphael-rag embeds each document using BGE-small-en-v1.5 (384 dims)
5. Vectors are upserted into Qdrant's `homelab_knowledge` collection
6. At query time, the Raphael assistant sends search requests to `/search`
7. Results are returned as semantically relevant document chunks

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, used here to run the BGE model without heavy dependencies. |
| **Cosine

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:21 PM EST.*
