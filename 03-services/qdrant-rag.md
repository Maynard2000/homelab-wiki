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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

- **Vector size:** 384
- **Distance metric:** Cosine similarity

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body with a `docs` array (each item has `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|--------|----------|------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (first 16 hex chars) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed—or that are new—are sent to the `/index` endpoint. Deleted files are detected by comparing previous keys against current ones and removed from the collection via a `FilterSelector`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

raphael-rag binds to `localhost:6333` for Qdrant, so port 6333 does not need to be exposed externally. The raphael-rag API on port 8002 is reachable from the lab-runner and other internal nodes.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002` where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` uses to locate the RAG service.

### Deployment Playbook

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct `qdrant_port` variable and sets the FastEmbed cache path under `{{ rag_root }}/cache`. The playbook ensures the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

### Running the Sync

The `sync_rag.py` tool is invoked from the lab-runner. It supports a `reset=True` parameter for a full rebuild (clears the hash cache and re-indexes everything). Normal runs are incremental—only diffs are pushed. The tool resolves the RAG node label from `inventory.json` for logging purposes.

### Key Dependencies

- **FastAPI** — web framework for the sidecar API
- **fastembed** — lightweight embedding library (no GPU required)
- **qdrant-client** — Python client for Qdrant operations
- **pydantic** — request/response schema validation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings with fast approximate nearest-neighbor queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine Similarity** | A distance metric measuring the angle between two vectors. A value of 1.0 means identical direction (maximum similarity); 0 means orthogonal. |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and documentation. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies like PyTorch. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, RAG search alongside the LLM). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes efficiently. |
| **FilterSelector** | A Qdrant client construct that identifies points to delete using field-based conditions rather than explicit IDs. |
| **Incremental Sync** | A strategy where only changed or new documents are processed, avoiding redundant re-embedding of unchanged content. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (YAML, etc.) rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:37 AM EST.*
