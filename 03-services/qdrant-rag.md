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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

| Model | Fields | Purpose |
|---|---|---|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | (query + top-k) | Semantic search request |

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method | Path / Location |
|---|---|---|
| `homelab-iac` | Local filesystem walk | `~/homelab-iac` |
| `lab-runner` | Local filesystem walk | `~/lab-runner` |
| `otterwiki` | SSH + remote Python | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets are stripped. A SHA-256 hash (truncated to 16 hex characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current set and removed from the collection.

A `reset` flag allows a full re-index, clearing all existing vectors first.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | 0.0.0.0 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing at the Orin host. The `WIKI_HOST` variable (used by `sync_rag.py` to SSH into OtterWiki) defaults to the Orin Nano host (`192.168.1.116`).

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting Jinja2 variables like `{{ rag_root }}` and `{{ qdrant_port }}` for paths and port numbers. The playbook was originally part of `migrate-tier0-to-orin-nano.yml` before being split into its own dedicated playbook for the Orin RAG stack.

### Startup Behavior

On import, `server.py` immediately:
1. Sets `FASTEMBED_CACHE_PATH` to the local cache directory.
2. Instantiates the `TextEmbedding` model (downloads weights on first run if not cached).
3. Connects to Qdrant at `http://localhost:6333`.
4. Calls `ensure_collection()` to create the `homelab_knowledge` collection if missing.

This means the FastAPI app is ready to accept requests as soon as the Uvicorn process starts — no additional initialization step is required.

### Typical Workflow

1. **lab-runner** executes `sync_rag.py` (manually or via scheduled task).
2. Documents are collected, redacted, hashed, and diffed against the cache.
3. Changed/new documents are POSTed to `http://192.168.1.128:8002/index` as a JSON batch.
4. raphael-rag embeds each document using BGE-small and upserts vectors into Qdrant.
5. Deleted documents are removed from the collection.
6. The hash cache is updated for the next incremental run.

At query time, the Raphael assistant sends a semantic search request to raphael-rag, which embeds the query with the BGE query prefix, searches Qdrant for the top-k nearest vectors, and returns matching document chunks for inclusion in the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **Qdrant** | An open-source vector similarity search engine used to store and query high-dimensional embeddings. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **FastAPI

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:50 AM EST.*
