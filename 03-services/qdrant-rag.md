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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries for improved retrieval accuracy, following the BGE model's recommended usage.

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

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset` boolean flag allows a full re-index by clearing the collection first.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). A hash cache at `~/.cache/raphael_rag_hashes.json` tracks previous digests. Only new or changed documents are sent to `/index`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (resolved from `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Documents that existed in the previous hash cache but are no longer present in the source are tracked and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base URL |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname (used in defaults) |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant listens on port 6333 and is accessed only via localhost from raphael-rag — it is not exposed externally. raphael-rag listens on port 8002 and is reachable over the network for the sync pipeline and assistant queries.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This playbook templates the server code, sets up the cache directory, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Includes raphael-rag deployment logic as part of a broader migration. It templates the server with configurable `qdrant_port` and `rag_root` variables, maintaining the same architecture (FastAPI + fastembed + Qdrant client).

### Data Flow Summary

1. **sync_rag.py** (lab-runner) collects `.md`, `.yaml`, `.yml`, `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Documents are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` (384-dim vectors).
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection via the localhost Qdrant client.
6. At query time, the assistant sends a search request to `/search`; raphael-rag embeds the query (with the BGE prefix) and returns semantically similar passages from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **fastembed** | A lightweight Python library for generating text embeddings locally, used here to run the BGE model without heavy dependencies. |
| **BAAI/bge-small

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:42 AM EST.*
