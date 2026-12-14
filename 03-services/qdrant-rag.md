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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. On startup, `ensure_collection()` checks whether it exists and creates it with `VectorParams(size=384, distance=Distance.COSINE)` if missing.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag that wipes the collection before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint. Deleted files are detected and removed from the collection via `FilterSelector` with `FieldCondition` matchers.

All document text passes through `redact_text()` before indexing, ensuring secrets are stripped.

### Key Configuration Values

| Setting | Value |
|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` |
| Qdrant URL | `http://localhost:6333` |
| Collection | `homelab_knowledge` |
| Model | `BAAI/bge-small-en-v1.5` |
| Vector size | 384 dimensions |
| Distance metric | Cosine |
| Cache path | `/opt/raphael-rag/cache` |

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

Qdrant listens only on localhost (not exposed externally). raphael-rag is reachable on port 8002 from the lab-runner for sync operations.

### Playbooks

The `deploy-orin-rag.yml` playbook deploys the raphael-rag service to the Orin host. The `migrate-tier0-to-orin-nano.yml` playbook handles migration scenarios, templating the Qdrant port via `{{ qdrant_port }}` and the cache root via `{{ rag_root }}`.

### Server Code Structure

The FastAPI app (`server.py`) initializes at module level:

1. Sets `FASTEMBED_CACHE_PATH` environment variable
2. Instantiates `TextEmbedding` with the BGE model
3. Creates a `QdrantClient` connected to localhost
4. Calls `ensure_collection()` to guarantee the collection exists

Pydantic models define the request schemas: `DocItem` (source, path, text), `IndexReq` (docs list + reset flag), and `SearchReq` for queries.

### Operational Flow

1. **Deploy**: Run `deploy-orin-rag.yml` to start Qdrant and raphael-rag on Orin
2. **Sync**: `sync_rag.py` runs on lab-runner, collecting and hashing documents
3. **Index**: Changed documents are POSTed to `http://agx-orin.home:8002/index`
4. **Query**: Raphael assistant sends search requests to `/search`, receives relevant passages, and feeds them as context to the LLM

The system is designed for incremental updates — repeated syncs only process files whose content has changed, minimizing embedding computation on the resource-constrained Orin hardware.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional embeddings |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` is the lightweight English variant |
| **fastembed** | A Python library that provides fast, local embedding generation without requiring a GPU or heavy frameworks |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction, 1 = orthogonal |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content fingerprints |
| **Sidecar** | A lightweight companion service deployed alongside another service (here, alongside the LLM inference server) |
| **Vector embedding** | A numerical representation (array of floats) of text that captures semantic meaning, enabling similarity search |
| **lab-runner** | The homelab's automation node that orchestrates sync jobs and tool execution |
| **OtterWiki** | A lightweight wiki application running

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:48 AM EST.*
