# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using **cosine distance** similarity. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration is:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` flag to wipe and rebuild the entire collection.

### Document Sources

The `sync_rag.py` pipeline collects from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also explicitly skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Stale documents — those present in the previous hash cache but no longer on disk — are identified and removed from the Qdrant collection. A `--reset` flag forces a full rebuild.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant DB | `orin` (`192.168.1.128`) | 6333 | HTTP (localhost only) |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 | HTTP |

Qdrant listens on `localhost:6333` and is not exposed externally. raphael-rag is reachable on the LAN at port 8002. The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services to the Orin Nano. Contains templated raphael-rag server code that uses `{{ rag_root }}` and `{{ qdrant_port }}` variables for flexible deployment paths.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`. Wiki documents are fetched via SSH to the `WIKI_HOST` (defaults to the Orin Nano at `192.168.1.116`), where OtterWiki stores its Markdown repository at `/opt/otterwiki/app-data/repository`.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `192.168.1.116` (Orin Nano) | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucinations. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:50 AM EST.*
