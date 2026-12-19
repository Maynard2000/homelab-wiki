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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy — a technique recommended by the BGE model family. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the **`homelab_knowledge`** collection if it doesn't already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI server exposes two primary endpoints:

- **`POST /index`** — Accepts a batch of documents (`docs` array) with optional `reset` flag. Each document carries `source`, `path`, and `text` fields. When `reset` is true, the collection is cleared before indexing.
- **`POST /search`** — Accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and credentials.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Files that existed in the previous hash cache but are no longer present are identified and removed from the Qdrant collection via `FilterSelector`.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (`WIKI_HOST`, defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin host where RAG runs |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks handle deployment to Orin:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services. Contains a templated version of the raphael-rag server code where `qdrant_port` is injected via Ansible variables (`{{ qdrant_port }}`), and the cache path uses `{{ rag_root }}/cache`.

### Service Flow

1. **Qdrant** starts as a standalone service on Orin, listening on `localhost:6333`.
2. **raphael-rag** starts as a FastAPI app on Orin, connecting to Qdrant at localhost. On boot, it ensures the `homelab_knowledge` collection exists.
3. **sync_rag.py** runs on lab-runner, collecting docs from repos and wiki, computing hashes, and POSTing changed documents to `http://agx-orin.home:8002/index`.
4. The Raphael assistant queries raphael-rag's `/search` endpoint during conversations to retrieve relevant context from the indexed knowledge base.

### Data Flow Summary

Documents flow from source repos and wiki → `sync_rag.py` (lab-runner) → HTTP POST to raphael-rag `/index` → embedding via `fastembed` → upsert into Qdrant. At query time, the assistant sends a search request → raphael-rag embeds the query → Qdrant returns top-k similar vectors → results are returned as context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, wrapping ONNX-optimized models like BGE. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors efficiently. |
| **Cosine distance

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:20 AM EST.*
