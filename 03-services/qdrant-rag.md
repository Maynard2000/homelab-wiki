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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the BGE asymmetric retrieval convention.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. It uses:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection only if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing existing points before inserting new ones.

### Document Sources

The `sync_rag.py` pipeline collects from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Stale entries—keys present in the previous hash cache but absent from the current collection—are detected and removed from Qdrant via a `FilterSelector` delete.

A `reset=True` flag bypasses the hash cache entirely, re-indexing all documents and clearing the collection first.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| raphael-rag API | 8002 | HTTP |
| Qdrant | 6333 | HTTP (localhost only) |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync pipeline constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of RAG services during tier-0 hardware transitions. This playbook templates the `server.py` file with the correct `qdrant_port` variable and sets `FASTEMBED_CACHE_PATH` to `{{ rag_root }}/cache`.

### Sync Execution

The `sync_rag.py` script is invoked as a tool from the lab-runner. It uses `run_ssh()` to pull OtterWiki markdown files from the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) via SSH with a 12-second timeout. The collected documents are batched and POSTed to the raphael-rag `/index` endpoint over HTTP.

### Key Dependencies

- **FastAPI** — ASGI web framework for the raphael-rag API
- **fastembed** — Lightweight embedding library wrapping ONNX models
- **qdrant-client** — Python client for Qdrant vector database
- **pydantic** — Request/response schema validation
- **python-dotenv** — Environment variable loading from `.env`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **ASGI** | Asynchronous Server Gateway Interface — a Python standard for async web frameworks (FastAPI uses this). |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **BAAI** | Beijing Academy of Artificial Intelligence — the research lab that created the BGE embedding models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar. |
| **FastAPI** | A modern, fast Python web framework for building APIs with automatic documentation. |
| **Fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Hash cache** | A local JSON file storing SHA-256 digests of indexed documents, enabling incremental sync by detecting changes. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models optimized for inference. |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to fingerprint document content.

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:12 AM EST.*
