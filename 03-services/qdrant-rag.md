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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates a Qdrant collection named **`homelab_knowledge`** if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic models:

- **`DocItem`** — a single document with fields `source`, `path`, and `text`.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag. When `reset` is `True`, the entire collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | Remote via SSH (`WIKI_HOST`) | `*.md` files |

Key behaviors:

- **Skip directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental hashing**: A SHA-256 digest (first 16 hex chars) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed (or are new) are sent to the `/index` endpoint.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are identified as stale and removed from the Qdrant index.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin host identifier |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner for sync operations.

### Deployment Playbook

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains raphael-rag setup logic, templating the Qdrant port and RAG root directory via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Running Sync

The sync is triggered by calling `sync_rag.run()` from the lab-runner. It accepts a `reset` parameter — when `True`, it forces a full re-index by clearing the collection and ignoring the hash cache. Under normal operation, only changed documents are pushed.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. It compares SHA-256 hashes against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. Deleted documents are removed from the collection.
6. The hash cache is updated for the next incremental run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling semantic similarity search. |
| **Qdrant** | The open-source vector database used in this homelab to store document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference stack) to provide supplementary functionality. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest, used here for change detection. |
| **Incremental sync** | Updating only

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:32 PM EST.*
