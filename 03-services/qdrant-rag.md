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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Skip list**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` directories are excluded.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Deletion tracking**: Files removed from the repos are detected and their vectors deleted from Qdrant.
- **Wiki collection**: Markdown files are fetched via SSH from the OtterWiki repository at `/opt/otterwiki/app-data/repository` on the `WIKI_HOST` (defaults to Orin Nano at `192.168.1.116`).

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Playbooks

Two Ansible playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services to Orin Nano, including RAG components. This playbook templates the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag endpoint |
| `WIKI_HOST` | Orin Nano (`192.168.1.116`) | OtterWiki SSH target |

The `RAG_URL` is consumed by `config.py` and used by `sync_rag.py` to construct the index endpoint (`{RAG_URL}/index`). The `WIKI_HOST` determines where the sync pipeline SSHes to collect OtterWiki markdown files.

### Data Flow Summary

1. `sync_rag.py` collects `.md`/`.yaml`/`.py` files from homelab-iac and lab-runner repos, plus `.md` files from OtterWiki via SSH.
2. Text is redacted, hashed, and diffed against the local hash cache.
3. Changed documents are POSTed to `http://192.168.1.128:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant, and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **Sidecar** | A companion service deployed alongside a main application to provide

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:15 AM EST.*
