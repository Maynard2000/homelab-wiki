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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI server (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before indexing. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` payload, embeds the query with the BGE prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: Markdown files are fetched from `wiki.home` via SSH (`run_ssh`) from `/opt/otterwiki/app-data/repository`, with a 12-second timeout.
- **Deletion tracking**: Stale keys (documents that no longer exist in any source) are identified and removed from the index.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's LAN address at port 8002.

### Playbooks

The `deploy-orin-rag.yml` Ansible playbook handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct Qdrant port and RAG root path, ensuring the FastAPI app, embedding model, and Qdrant client are configured consistently. The `migrate-tier0-to-orin-nano.yml` playbook also provisions the RAG sidecar as part of a broader migration, templating the same server code with `{{ qdrant_port }}` and `{{ rag_root }}` variables.

### Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. The `TextEmbedding` model (`BAAI/bge-small-en-v1.5`) is loaded at import time.
3. `QdrantClient` connects to `http://localhost:6333`.
4. `ensure_collection()` runs at startup, creating `homelab_knowledge` if absent.
5. The FastAPI app begins serving on port 8002.

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner toolchain. It reads `RAG_URL` from `config.py` (which loads from `.env`), collects documents, computes diffs against the hash cache, and POSTs changed documents to `{RAG_URL}/index`. The tool is labeled `sync_rag` and described as: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cos

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:57 PM EST.*
