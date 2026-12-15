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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag that wipes the collection before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Files removed from repos are tracked and deleted from the Qdrant collection via `FilterSelector`.
- **Wiki collection**: Markdown files are fetched from `wiki.home` over SSH by running a Python one-liner that reads `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when pushing documents to the `/index` endpoint.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services; contains a templated version of the raphael-rag server code with `{{ rag_root }}` and `{{ qdrant_port }}` variables, indicating the RAG stack can be parameterized for different hosts.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (Qdrant's own)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — Request/response model validation

The sync pipeline requires no external dependencies beyond the standard library (`hashlib`, `urllib.request`, `json`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and redaction.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from repos and wiki.
2. Changed/new documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document's text using BAAI/bge-small-en-v1.5.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to `/search`, receives relevant document chunks, and injects them into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web applications, used by FastAPI. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **BAAI** | Beijing Academy of Artificial Intelligence — the research lab that created the BGE embedding models. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning for similarity comparison. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic validation. |
| **Fastembed** | A lightweight Python library by Qdrant for generating text embeddings without heavy dependencies. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:54 AM EST.*
