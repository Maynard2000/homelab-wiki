# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it doesn't already exist.

### API Models (Pydantic)

| Model | Fields | Purpose |
|---|---|---|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | query text + params | Semantic search request |

### sync_rag.py — Document Sync Pipeline

This script runs on the **lab-runner** and performs incremental indexing:

1. **Collect** documents from three sources:
   - `homelab-iac` repo (`~/homelab-iac`)
   - `lab-runner` repo (`~/lab-runner`)
   - OtterWiki (SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository`)
2. **Filter**: only `.md`, `.yaml`, `.yml`, `.py` files; skips `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
3. **Redact**: all text passes through `redact_text()` before indexing.
4. **Hash & diff**: SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new documents are sent. Deleted files are tracked and removed from the index.
5. **Push**: POSTs to `{RAG_URL}/index` with the batch of changed docs.

A `reset=True` flag forces a full re-index, clearing all previous hashes.

### Key Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI sidecar to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. Templates the `server.py` with the correct `qdrant_port` variable and cache paths.

### Service Flow

1. **Qdrant** runs as a standalone service on Orin, listening on `localhost:6333`.
2. **raphael-rag** starts, initializes the `bge-small-en-v1.5` embedder, connects to Qdrant, and ensures the `homelab_knowledge` collection exists.
3. **sync_rag.py** is invoked periodically (or on demand) from the lab-runner. It collects, diffs, and pushes documents.
4. At query time, the Raphael assistant calls `{RAG_URL}/search` with a natural-language query. raphael-rag embeds the query (with the BGE prefix), sends it to Qdrant for cosine similarity search, and returns ranked results.

### File Layout on Orin

```
/opt/raphael-rag/
├── server.py          # FastAPI app
├── cache/             # fastembed model cache
└── ...
```

The Qdrant data directory is excluded from sync (`qdrant_storage` in `SKIP_PARTS`), keeping the index pipeline focused on source documents only.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM first searches a knowledge base for relevant documents, then uses those results to ground its answer, reducing hallucinations. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings with fast approximate nearest-neighbor queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A value of 0 means identical direction (maximum similarity); 1 means orthogonal. |
| **bge-small-en-v1.5** | A compact English embedding model from BAAI (Beijing Academy of AI). Produces 384-dim vectors; designed for efficient retrieval tasks. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose `/index` and `/search` endpoints. |
| **Py

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:19 AM EST.*
