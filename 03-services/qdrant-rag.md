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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Client URL | `http://localhost:6333` |

### API Endpoints

The FastAPI app (`server.py`) exposes two primary routes:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` with a query string, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current scan) are identified and removed from the Qdrant collection. A `--reset` flag forces a full re-index.

Wiki documents are fetched by SSH-ing into `WIKI_HOST` (defaults to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for all `.md` files, returning them as JSON.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc fetch |
| `SSH_USER` | `$USER` | SSH user for wiki sync |

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | Orin (localhost only) |
| raphael-rag | 8002 | Orin |

Qdrant is bound to localhost on the Orin host — it is never exposed to the network. raphael-rag is the sole consumer.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles initial deployment of raphael-rag to the Orin host. It templates `server.py` with the correct `qdrant_port` variable and sets up the FastAPI application. The playbook `migrate-tier0-to-orin-nano.yml` also contains the raphael-rag server template, indicating a migration path or parallel deployment consideration for the Orin Nano.

### Sync Execution

`sync_rag.py` is invoked from the lab-runner toolchain. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for human-readable logging. The tool is registered under the name `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

The sync targets `RAG_URL/index` (e.g., `http://agx-orin.home:8002/index`) via HTTP POST. The `reset` parameter controls whether the full collection is wiped before re-indexing.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to raphael-rag's `/index` endpoint.
3. raphael-rag embeds each document chunk using `fastembed` (BAAI/bge-small-en-v1.5).
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to `/search`, which returns semantically relevant chunks for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional embeddings. |
| **Embedding** | A fixed-length numerical vector (here, 384 dimensions) that represents the semantic meaning of a text chunk. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar content. |
| **fastembed

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:01 PM EST.*
