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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following BGE best practices.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query, embeds it with the BGE query prefix, and returns the top-k most similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed (or new documents) are sent to the `/index` endpoint.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Documents that previously existed but are no longer found in the source repos are tracked and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index, clearing and rebuilding the entire collection.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 |
| OtterWiki | `orin-nano.home` | SSH (22) |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`orin-nano.home`). Both are overridable via `.env`.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This playbook templates the server code, ensuring the Qdrant client URL uses the correct `qdrant_port` variable.
- **`migrate-tier0-to-orin-nano.yml`** — Contains the raphael-rag server definition as part of a broader migration effort. The templated server code mirrors the production `server.py`, with `FASTEMBED_CACHE_PATH` set to `{{ rag_root }}/cache`.

### Running the Sync

The sync is invoked as a tool from the lab-runner agent:

```
sync_rag(reset=False)
```

It resolves the RAG node label from `inventory.json` for logging, collects all documents, diffs against the hash cache, and POSTs the delta to `{RAG_URL}/index`. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Data Flow Summary

1. **sync_rag.py** (lab-runner) collects `.md`, `.yaml`, `.yml`, `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Documents are redacted, hashed, and diffed against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. **raphael-rag** (Orin) embeds each document chunk using `BAAI/bge-small-en-v1.5` via `fastembed`.
5. Embeddings are upserted into the `homelab_knowledge` collection in **Qdrant** (`localhost:6333`).
6. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with BGE prefix) and returns semantically relevant chunks from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:33 PM EST.*
