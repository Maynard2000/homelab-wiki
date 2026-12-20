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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended to improve retrieval quality:

> `"Represent this sentence for searching relevant passages: "`

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines request/response schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — query payload for semantic search.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key and hashed with SHA-256 (first 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing the previous hash set against the current one and are removed from the Qdrant collection via a `FilterSelector`. A full `reset=True` rebuild clears and re-indexes everything.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

The raphael-rag service exposes at least two endpoints:

- **`POST /index`** — accepts `IndexReq` (list of docs + reset flag).
- **`POST /search`** — accepts `SearchReq`, returns semantically matched documents.

### Environment Variables

From `config.py`:

```
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

The default `ORIN_HOST` is `agx-orin.home`, so the full default RAG URL is `http://agx-orin.home:8002`.

### Ansible Playbooks

Two playbooks handle deployment to the Orin Nano / Orin hosts:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI sidecar.
- **`migrate-tier0-to-orin-nano.yml`** — migrates tier-0 services (including RAG) to the Orin Nano. This playbook templates the Qdrant client URL using `{{ qdrant_port }}` and sets the fastembed cache path to `{{ rag_root }}/cache`.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It:

1. Collects documents from all three sources.
2. Compares SHA-256 hashes against the local cache.
3. Sends changed/new documents to `POST {RAG_URL}/index`.
4. Removes stale documents from the Qdrant collection.
5. Updates the hash cache file.

Wiki documents are fetched over SSH from the `WIKI_HOST` (defaults to `orin-nano.home`) by running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and outputs JSON.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **bge-small-en-v1.5** | A compact embedding model from BAAI that produces 384-dimensional vectors optimized for English-language semantic search. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 2 (opposite). Commonly used for text embeddings. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect document changes efficiently. |
| **Sidecar** | A companion service that runs alongside a main application, providing supplementary functionality (here, RAG search for the assistant). |
| **Pydantic** | A Python data validation library using type hints. Used to define and validate API request/response models

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:36 PM EST.*
