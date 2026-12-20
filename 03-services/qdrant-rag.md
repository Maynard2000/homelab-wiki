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
|---------|-------|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection only if it doesn't already exist.

### API Models (Pydantic)

| Model | Fields | Purpose |
|-------|--------|---------|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | query text + params | Semantic search request |

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method | Allowed extensions |
|--------|--------|--------------------|
| `homelab-iac` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` | `.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by `source + path`. A SHA-256 digest (truncated to 16 hex chars) is computed and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose digest has changed — or all documents on a `--reset` run — are sent to the `/index` endpoint. Stale keys (files that no longer exist) are detected and removed from the Qdrant collection via a `FilterSelector`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — A migration playbook that also provisions raphael-rag components. It uses a templated `qdrant_port` variable (`{{ qdrant_port }}`) for the Qdrant client URL, allowing flexible port configuration during migration.

Both playbooks inline the FastAPI app definition and ensure the collection is created at deploy time via `ensure_collection()`.

### Environment Variables

| Variable | Default | Role |
|----------|---------|------|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache dir |

### Operational Flow

1. **Deploy**: Run `deploy-orin-rag.yml` to provision raphael-rag and Qdrant on Orin.
2. **Initial sync**: Run `sync_rag.py --reset` to index all documents from scratch.
3. **Periodic sync**: Run `sync_rag.py` (no flags) for incremental updates — only changed/new/deleted files are processed.
4. **Query**: The Raphael assistant calls `POST /search` on raphael-rag with a natural-language query. The app embeds the query (with BGE prefix), searches Qdrant, and returns matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as vectors and finds the nearest matches using distance metrics like cosine similarity. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Range 0–2; lower means more similar. |
| **SHA-256** | A cryptographic hash function.

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:39 PM EST.*
