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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following BGE best practices.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing existing points before inserting new ones.

### Document Sources

The `sync_rag.py` pipeline collects from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources.
2. Computes a 16-character hex digest for each document's text.
3. Compares against the previous cache — only documents with changed or new digests are sent to `/index`.
4. Detects stale keys (documents that no longer exist) and removes their vectors from Qdrant.
5. Writes the updated hash cache.

A `reset=True` flag bypasses the cache entirely, re-indexing everything.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the server code, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when posting documents to the `/index` endpoint.

### Dependencies

raphael-rag requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (downloads and caches the BGE model)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — Request/response schema validation

### Wiki Sync via SSH

OtterWiki documents are not read from a local mount. Instead, `sync_rag.py` SSHes into `WIKI_HOST` (defaults to `orin-nano.home`) and runs a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON. This keeps the sync pipeline self-contained on the lab-runner without requiring shared filesystems.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web applications, used by FastAPI. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning for similarity comparison. |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and docs. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection. |
| **Sidecar** | A companion service deployed alongside a main application, providing supplementary functionality (here, RAG search). |
| **Vector similarity search** | Finding the most semantically similar documents by comparing embedding vectors in high-dimensional space. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:52 AM EST.*
