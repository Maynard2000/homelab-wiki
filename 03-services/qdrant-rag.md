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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` — a standard BGE query instruction that improves retrieval quality.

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
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` boolean. When `reset` is true, the collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed (or new documents) are sent to the `/index` endpoint.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (resolved from `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Documents that previously existed but are no longer found in any source are identified and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all collected documents.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable on the homelab network.

### Ansible Playbooks

Two playbooks handle deployment to the Orin Nano / Orin tier:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin node. It templates the server code with the correct `qdrant_port` variable and sets up the application directory structure.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of services (including RAG) to the Orin Nano tier. It templates the same server.py structure, parameterizing the Qdrant connection URL via `{{ qdrant_port }}`.

### Runtime Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model files**: `BAAI/bge-small-en-v1.5` (auto-downloaded by fastembed on first run, cached at `/opt/raphael-rag/cache`)
- **Qdrant server**: Must be running and accessible on `localhost:6333` before raphael-rag starts

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents from homelab-iac, lab-runner, and OtterWiki.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into the `homelab_knowledge` Qdrant collection.
4. At query time, the Raphael assistant sends a search request to `/search`, which embeds the query, performs cosine similarity search in Qdrant, and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and finds the nearest matches to a query vector. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings locally, without requiring a GPU or heavy frameworks. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:29 AM EST.*
