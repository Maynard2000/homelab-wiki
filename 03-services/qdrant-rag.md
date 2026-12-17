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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its configuration:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset` flag allows a full re-index.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | Remote via SSH | `.md` files only |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only documents whose hash changed (or that are new) are sent to the `/index` endpoint.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Documents that previously existed but are no longer present in the source are tracked and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents, bypassing the hash cache.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base URL |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname/IP |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant listens on port 6333 and is only accessed locally by raphael-rag — it is not exposed externally. The raphael-rag FastAPI app binds to port 8002 and is reachable across the network for sync and search operations.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag application to the Orin host. This playbook sets up the FastAPI server, configures the Qdrant client connection, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the raphael-rag server code with the correct `qdrant_port` and `rag_root` variables, ensuring the Qdrant client URL and FastEmbed cache path are set correctly for the target host.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents from three sources.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag generates embeddings using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. When Raphael needs context, a search query is sent to `/search`, which returns semantically relevant document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite). Lower means more similar. |
| **SHA-256** | A cryptographic hash function producing a

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:39 AM EST.*
