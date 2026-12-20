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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary endpoints with Pydantic models:

- **`POST /index`** — accepts an `IndexReq` containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — accepts a `SearchReq` for semantic queries against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing to strip secrets.

Incremental sync works by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose content hash has changed are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current file set, and stale entries are removed from Qdrant. A `reset=True` flag forces a full rebuild.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki sync |

## Deployment & Wiring

### Ports

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant's port 6333 is bound to localhost — it is not exposed externally. Only raphael-rag's port 8002 is reachable over the network.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This playbook templates the server code, ensuring the Qdrant client URL uses the correct port variable (`qdrant_port`).
- **`migrate-tier0-to-orin-nano.yml`** — Contains the raphael-rag server template as part of a broader migration effort. The template is identical in structure, parameterizing the Qdrant URL and cache path via Ansible variables (`{{ rag_root }}`, `{{ qdrant_port }}`).

### Server Startup

The `server.py` module initializes at import time:

1. Sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. Instantiates the `TextEmbedding` model (`BAAI/bge-small-en-v1.5`).
3. Creates a `QdrantClient` connected to `http://localhost:6333`.
4. Calls `ensure_collection()` to create the `homelab_knowledge` collection if missing.

### Sync Execution

The `sync_rag.py` tool is invoked as a lab-runner tool. It resolves the RAG node label from `inventory.json` for logging, collects all documents, diffs against the hash cache, and POSTs the delta to `{RAG_URL}/index`. The `RAG_INDEX_URL` is constructed as `f"{RAG_URL.rstrip('/')}/index"`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A Python library that provides a simple interface to run embedding models (like BGE) locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (opposite). Lower means more similar. |
| **Sidecar** | A companion service deployed alongside a main application

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:01 AM EST.*
