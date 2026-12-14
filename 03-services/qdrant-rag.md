# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag  │────▶│  Qdrant DB     │   │
│  │  :8002        │     │  :6333         │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                  │
└──────────┼─────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether it exists and creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Document Sources

`sync_rag.py` gathers documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed — or that are new — are sent to the `/index` endpoint. Stale entries (keys present in the previous hash cache but absent from the current document set) are detected and removed from the Qdrant collection. A `reset=True` flag forces a full re-index.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

The `RAG_URL` variable in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Deployment Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag server setup as part of a broader migration, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Sync Execution

`sync_rag.py` is invoked as a tool within the lab-runner framework. It uses `run_ssh()` to pull OtterWiki markdown files from the wiki host (defaulting to `orin-nano.home` per `WIKI_HOST` in `config.py`). The wiki documents are collected via an inline Python script executed over SSH, which walks the repository directory and outputs JSON. The lab-runner's `inventory.json` is consulted to resolve the RAG node's hostname for logging purposes.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Documents are hashed and compared against the local cache.
3. Changed/new documents are POSTed to `raphael-rag:8002/index`.
4. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix), searches Qdrant, and returns matching passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Qdrant** | The specific open-source vector database used here, running on port 6333. |
| **Embedding** | A numerical representation (here, a 384-dimensional vector) of text that captures semantic meaning, produced by a model like BGE. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant used here. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Lower is more similar. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:57 PM EST.*
