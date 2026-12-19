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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection only if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset` flag) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` boolean to wipe and rebuild the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | Remote via SSH | `*.md` files |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only new or changed documents are sent to `/index`.
- **Deletion detection**: Documents that existed in the previous hash cache but are no longer present are identified and removed from the Qdrant index.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Service URLs

| Service | Host | Port |
|---|---|---|
| raphael-rag API | `agx-orin.home` | 8002 |
| Qdrant (internal) | `localhost` | 6333 |
| OtterWiki (source) | `orin-nano.home` | — |

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the `server.py` file with the correct `qdrant_port` variable and `rag_root` path.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP (localhost only) |
| 8002 | raphael-rag API | HTTP |

Qdrant's port 6333 is bound to localhost only — it is never exposed externally. The raphael-rag API on port 8002 is accessible on the local network for the sync pipeline and assistant tools.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002` where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` uses to reach the RAG service. The `WIKI_HOST` variable (defaulting to `orin-nano.home`) controls where OtterWiki documents are fetched from.

### Operational Flow

1. Qdrant starts as a service on Orin, listening on port 6333.
2. raphael-rag starts as a FastAPI app on Orin, connecting to Qdrant at localhost:6333 and listening on port 8002.
3. On first startup, `ensure_collection()` creates the `homelab_knowledge` collection.
4. The `sync_rag.py` tool is invoked from lab-runner, collecting documents from all three sources, computing hashes, and POSTing changed documents to `http://agx-orin.home:8002/index`.
5. The Raphael assistant queries the RAG service via `/search` for semantic retrieval during conversations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant. |
| **BAAI** | Beijing Academy of Artificial Intelligence — the research lab that published the BGE model family. |
| **FastAPI** | A modern Python web framework for building APIs, used here to

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:18 PM EST.*
