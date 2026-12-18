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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a search request, embeds the query, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Files that existed in the previous hash cache but are no longer present are identified and removed from the Qdrant collection.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports & URLs

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. Internally, raphael-rag connects to Qdrant at `http://localhost:6333`.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano, templating the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API URL |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

All variables are loaded from a `.env` file in the lab-runner base directory via `python-dotenv`.

### Dependencies

The raphael-rag server relies on:

- **FastAPI** — ASGI web framework for the API layer
- **fastembed** — lightweight embedding library (wraps ONNX models)
- **qdrant-client** — Python client for Qdrant's REST/gRPC API
- **Pydantic** — request/response schema validation

The sync pipeline uses only standard library modules (`hashlib`, `json`, `urllib.request`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and redaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve answer accuracy and reduce hallucination. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web frameworks (FastAPI is built on it). |
| **BGE** | BAAI General Embedding — a family of open-source text embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Embedding** | A fixed-length numerical vector that represents the semantic meaning of a text chunk. |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and OpenAPI docs. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling fast CPU inference. |
| **SHA-256** | A cryptographic

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:31 PM EST.*
