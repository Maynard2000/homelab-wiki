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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for asymmetric retrieval quality.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup via `ensure_collection()`. It is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k most similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip list**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage` directories are excluded.
- **Deletion tracking**: Files removed from repos are detected and their vectors deleted from Qdrant.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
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

Deployment is handled by the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook:

1. Ensures the Qdrant service is running on Orin.
2. Deploys the raphael-rag FastAPI application to `/opt/raphael-rag/`.
3. Sets up the model cache directory.
4. Configures the service to start on boot.

A migration playbook (`migrate-tier0-to-orin-nano.yml`) also references the RAG stack, templating the Qdrant port and RAG root path for flexible deployment across nodes.

### Service Dependencies

```
Qdrant (systemd) ──▶ raphael-rag (systemd)
                         │
                         ▼
              sync_rag.py (lab-runner cron/tool)
```

Qdrant must be running before raphael-rag starts, as the `ensure_collection()` call executes at application startup. The sync pipeline is invoked on-demand by the Raphael assistant or manually — it is not a continuous daemon.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from repos + wiki.
2. Changed docs are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each chunk using BAAI/bge-small-en-v1.5.
4. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to `/search`.
6. Results are injected into the LLM prompt as context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve accuracy and reduce hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BAAI/bge-small-en-v1.5** | A compact embedding model (384 dims) from the Beijing Academy of AI, optimized for English passage retrieval. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Range 0–2; lower means more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:50 PM EST.*
