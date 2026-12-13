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

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection only if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` boolean. When `reset` is true, the collection is wiped before re-indexing.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Deleted documents—those present in the previous hash cache but absent from the current collection—are also tracked and removed from Qdrant.

The `run()` function accepts a `reset` parameter. When set to `True`, all documents are re-indexed regardless of hash state, providing a full rebuild capability.

### Wiki Document Collection

OtterWiki documents are fetched via SSH. The script runs a Python one-liner on the wiki host (`WIKI_HOST`, defaulting to the Orin Nano at `192.168.1.116`) that walks the repository directory, reads all `.md` files, and returns them as JSON. This avoids needing a direct filesystem mount.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only, ensuring it is not reachable from other network hosts. raphael-rag is accessible on the LAN at port 8002.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing to the Orin host. This is used by `sync_rag.py` to construct the index endpoint URL (`{RAG_URL}/index`).

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — web framework
- **fastembed** — embedding model runtime
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response models

The sync pipeline (`sync_rag.py`) uses only standard library modules (`hashlib`, `json`, `urllib.request`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and text redaction.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. It compares SHA-256 hashes against the local cache to identify changes.
3. Changed/new documents are POSTed to `http://192.168.1.128:8002/index`.
4. raphael-rag embeds each document using BAAI/bge-small-en-v1.5.
5. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
6. At query time, the search endpoint embeds the query string and performs a cosine similarity search against the collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **Embedding** | A numerical vector representation of text. Similar texts produce similar vectors, enabling semantic search. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:29 AM EST.*
