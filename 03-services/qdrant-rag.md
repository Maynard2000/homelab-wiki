# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup via `ensure_collection()`. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed (or are new) are sent to the `/index` endpoint.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: Markdown files are fetched from `wiki.home` via SSH (`run_ssh`), reading from `/opt/otterwiki/app-data/repository`. The `WIKI_HOST` variable defaults to `ORIN_NANO_HOST` (`orin-nano.home`).
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything, useful after model or collection changes.
- **Stale deletion**: Documents whose paths no longer exist in the source repos are identified and removed from the Qdrant collection.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source for sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

Deployment is managed through the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` from Ansible inventory. The migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains raphael-rag deployment logic, reflecting the service's history of being moved between Orin Nano and Orin hosts.

### Service Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. The `TextEmbedding` model (`BAAI/bge-small-en-v1.5`) is loaded at import time.
3. `QdrantClient` connects to `http://localhost:6333`.
4. `ensure_collection()` runs at startup, creating `homelab_knowledge` if it doesn't exist.
5. The FastAPI app begins serving on port 8002.

### Sync Invocation

The sync tool is invoked as a tool call from the Raphael assistant or manually. It reads `RAG_URL` from `config.py` (which loads `.env`), collects documents, diffs against cached hashes, and POSTs changed documents to `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling semantic (meaning-based) similarity search rather than keyword matching. |
| **Qdrant** | The open-source vector database used here. It stores document embeddings and performs fast approximate nearest-neighbor (ANN) search. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:26 PM EST.*
