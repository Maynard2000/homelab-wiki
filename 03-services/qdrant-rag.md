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

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at import time and creates the collection only if it doesn't already exist, making the service idempotent on restart.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are removed from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. This is the single configuration point that `sync_rag.py` uses to reach the indexing endpoint.

### Ansible Playbooks

Deployment is managed through two playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to Orin.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services; contains the raphael-rag server template with parameterized `qdrant_port` via Jinja2 templating (`{{ qdrant_port }}`), allowing flexible port assignment during migration.

### Service Dependencies

raphael-rag requires:

1. **Qdrant** running on `localhost:6333` (started before raphael-rag)
2. **fastembed** model cache at `/opt/raphael-rag/cache` (pre-downloaded or fetched on first run)
3. **Python environment** with `fastapi`, `qdrant-client`, `fastembed`, and `pydantic` installed

The sync pipeline additionally requires SSH access from lab-runner to `wiki.home` for OtterWiki document collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors (embeddings). |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; values closer to 0 mean more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes efficiently. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the main Raphael assistant). |
| **Idempotent** | An operation that produces the same result whether run once or multiple times — important for safe restarts. |
| **Jinja2** | A Python templating engine used by Ansible to inject variables (like `{{ qdrant_port }}`) into configuration files and scripts. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:47 AM EST.*
