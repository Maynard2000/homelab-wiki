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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic models:

- **`DocItem`** — a single document with fields `source`, `path`, and `text`.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag. When `reset` is `True`, the entire collection is wiped before re-indexing.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets are stripped. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (keys present in the previous hash cache but absent from the current scan) are also tracked and removed from the collection.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin host for LLM/RAG services |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| raphael-rag API | 8002 | HTTP |
| Qdrant | 6333 | HTTP (localhost only) |

### Playbooks

Two Ansible playbooks handle deployment to the Orin Nano / Orin hosts:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application. It templates `server.py` with the correct `qdrant_port` and `rag_root` variables, ensuring the Qdrant client connects to `http://localhost:{qdrant_port}`.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG) to the Orin Nano. It templates the same `server.py` structure with environment-specific paths.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It can be run with `reset=True` for a full rebuild or with default settings for incremental updates. The tool resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable output.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `RAG_URL/index` as an `IndexReq` payload.
3. raphael-rag embeds each document using `fastembed` (BAAI/bge-small-en-v1.5).
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection via `qdrant_client`.
5. At query time, the search endpoint embeds the query (with BGE prefix) and performs a cosine similarity search against the collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional embeddings and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings locally, without requiring a GPU or heavy frameworks. |
| **BAAI/bge-small-en-v1.5** | A specific embedding model from the Beijing Academy of AI. Produces 384-dimensional vectors optimized for English text retrieval. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite). Lower means more similar. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **Sidecar** | A companion service deployed alongside a main application. raphael-rag acts as a sidecar to the Raphael assistant. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:40 AM EST.*
