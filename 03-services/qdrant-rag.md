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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is auto-created on startup if it does not already exist, configured with `VectorParams(size=384, distance=Distance.COSINE)`.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint.
- **Deletion tracking**: Documents that have been removed from the source repos are identified and deleted from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` at `/opt/otterwiki/app-data/repository`, collecting all `.md` files.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin host running RAG + Qdrant |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner and other internal services.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the homelab-iac repository. This playbook provisions the raphael-rag FastAPI application on the Orin host. A related playbook, **`migrate-tier0-to-orin-nano.yml`**, handles migration scenarios and uses templated variables (e.g., `{{ rag_root }}`, `{{ qdrant_port }}`) for flexible deployment paths.

### Runtime Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model cache**: Pre-downloaded at `/opt/raphael-rag/cache` to avoid runtime downloads
- **Qdrant server**: Must be running on localhost:6333 before raphael-rag starts

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting docs from repos and wiki
2. Documents are hashed and compared against the local cache
3. Changed/new docs are POSTed to `http://agx-orin.home:8002/index`
4. raphael-rag embeds each document using `bge-small-en-v1.5`
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection
6. At query time, the Raphael assistant sends search requests to `/search`
7. raphael-rag embeds the query, searches Qdrant, and returns matching passages

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as vectors and finds the most similar ones to a query vector. |
| **Embedding** | A numerical vector representation of text. Semantically similar texts produce similar vectors. |
| **bge-small-en-v1.5** | A lightweight embedding model from BAAI that produces 384-dimensional vectors optimized for English text retrieval. |
| **fastembed** | A Python library for generating text embeddings efficiently, used here to run the bge model locally. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower distance = more similar. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin). |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests.

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:37 AM EST.*
