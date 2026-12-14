# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup if it does not already exist. It is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically similar documents from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `wiki.home` via SSH | All `.md` files |

The sync process uses SHA-256 hashing (cached in `~/.cache/raphael_rag_hashes.json`) to detect changes. Only new or modified documents are sent to the `/index` endpoint. Deleted files are identified by comparing previous hashes against the current file set and removed from the Qdrant collection. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. All document text passes through `redact_text()` before indexing to strip sensitive content.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook ensures the FastAPI application is installed with its dependencies (`fastapi`, `fastembed`, `qdrant-client`, `pydantic`) and that the model cache directory exists.

A migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains the raphael-rag server template, reflecting the service's history of being moved between Orin Nano and Orin hosts as the homelab's compute tier evolved.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable output. The sync can be run in two modes:

- **Incremental** (default): only changed/new files are indexed; deletions are detected and removed.
- **Full reset** (`reset=True`): the entire collection is rebuilt from scratch.

The sync tool communicates with raphael-rag via `urllib.request` to the `/index` endpoint, sending documents in batches.

### Dependencies

- **Python libraries**: `fastapi`, `uvicorn`, `fastembed`, `qdrant-client`, `pydantic`
- **Model**: `BAAI/bge-small-en-v1.5` (downloaded on first run, cached locally)
- **External**: Qdrant vector database (runs as a separate service on Orin)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as vectors and finds the closest matches to a query vector. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models like BGE. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower means more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, RAG capabilities).

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:50 AM EST.*
