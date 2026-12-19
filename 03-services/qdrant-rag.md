# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌──────────────────────────────────────────────────┐
│  Orin (agx-orin.home)                           │
│                                                  │
│  ┌───────────────┐      ┌────────────────┐       │
│  │  raphael-rag  │─────▶│  Qdrant DB     │       │
│  │  :8002        │      │  :6333         │       │
│  └───────┬───────┘      └────────────────┘       │
│          │                                       │
└──────────┼──────────────────────────────────────┘
           │  HTTP (POST /index, /search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection only if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and a boolean `reset` flag. When `reset` is true, the existing collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` in repo |

Key behaviours:

- **Incremental hashing**: A SHA-256 digest (first 16 hex chars) of each document's text is cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed (or that are new) are sent to the `/index` endpoint.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are reported as stale and removed from the index.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` forces a full re-index and clears the hash cache.

### Environment Variables (from `config.py`)

| Variable | Default | Role |
|---|---|---|
| `ORIN_HOST` | `agx-orin.home` | Host running RAG |
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the lab network at port 8002.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct `qdrant_port` and `rag_root` variables, sets up the cache directory, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. It templates the same FastAPI server code with adjusted host/port variables.

### Service Startup

The raphael-rag application is a FastAPI app titled **"Raphael RAG Sidecar (Orin Nano)"**. On startup, `ensure_collection()` runs immediately at module import time, creating the Qdrant collection if needed. The `TextEmbedding` model is loaded once at startup and reused for all subsequent requests.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via fastembed.
4. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to `/search`, which embeds the query (with the BGE prefix) and returns the most similar documents from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Used here to compare document and

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:17 AM EST.*
