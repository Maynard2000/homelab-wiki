# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors optimized for English-language semantic search. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines three request/response models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (defaults to `False`). When `reset` is `True`, the collection is wiped before re-indexing.
- **`SearchReq`** — carries the query string for semantic search.

### sync_rag.py — Document Collection Pipeline

The sync tool runs on **lab-runner** and gathers documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is passed through `redact_text()` to strip secrets before indexing.

Incremental sync is achieved via SHA-256 hashing. A hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing the previous hash set against the current one and issuing removal requests.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host where RAG runs |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network for sync operations.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG) to the Orin Nano. This playbook templates the server code with the correct `qdrant_port` variable and sets `FASTEMBED_CACHE_PATH` to the appropriate `rag_root` directory.

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner toolchain. It accepts a `reset` parameter — when `True`, it forces a full re-index by wiping the collection and re-sending all documents. The tool resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable output.

### Data Flow Summary

1. `sync_rag.py` collects `.md`, `.yaml`, `.yml`, `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Files are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. Deleted documents are removed from the collection based on stale hash detection.
6. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix), performs a cosine similarity search in Qdrant, and returns matching passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed**

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:51 PM EST.*
