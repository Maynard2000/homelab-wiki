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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (default `False`) to wipe and re-index.
- **`SearchReq`** — carries the query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental sync:** SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are sent to `/index`. Deleted files are tracked and removed from the collection.
- **Reset mode:** Passing `reset=True` forces a full re-index of all documents.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | Host running OtterWiki |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network for sync operations.

### Ansible Playbooks

The deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This playbook templates the `server.py` file, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` for environment-specific paths.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services. Contains the raphael-rag server template with the same structure, parameterized for the target host.

Both playbooks inline the FastAPI server code as a Jinja2 template, ensuring the Qdrant client URL and cache path are set correctly for each deployment target.

### Runtime Flow

1. **Startup:** raphael-rag initializes the `fastembed` model and calls `ensure_collection()` to create the Qdrant collection if needed.
2. **Indexing:** `sync_rag.py` on lab-runner collects documents, computes hashes, and POSTs changed documents to `POST /index` on raphael-rag.
3. **Search:** At query time, Raphael sends a search request to raphael-rag, which embeds the query, searches Qdrant via cosine similarity, and returns ranked results.

The architecture keeps the embedding model and vector database co-located on Orin, minimizing latency. The sync pipeline runs remotely from lab-runner, pulling wiki content over SSH and pushing index updates over HTTP.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Pydantic** | A Python data validation library using type hints; used to define request/response models. |
| **Fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; values closer to 0 mean more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect document changes. |
| **Sidecar**

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:52 PM EST.*
