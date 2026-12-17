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

On startup, raphael-rag calls `ensure_collection()`, which checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files only |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Documents that existed in the previous hash cache but no longer appear in the source are identified and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents.

Wiki documents are collected by SSH-ing into `WIKI_HOST` (defaults to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host running Qdrant + RAG |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed to the network. raphael-rag listens on port 8002 and is reachable by the lab-runner sync tool and the Raphael assistant.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct Qdrant port and RAG root path.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano. It templates the same server code with adjusted paths.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. **raphael-rag** embeds each document chunk using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query and performs a cosine similarity search against Qdrant, returning relevant context chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to serve the raphael-rag endpoints. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A Python library that provides a simple interface to run embedding models (like BGE) locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (orthogonal) to 1 (identical direction). |
| **Embedding

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:23 PM EST.*
