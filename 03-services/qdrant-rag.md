# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

The Qdrant Vector DB and **raphael-rag** sidecar form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings; raphael-rag is a FastAPI application that sits alongside it, handling document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

The architecture is intentionally lightweight and co-located. Both services run on the **Orin** host (`orin` / `192.168.1.128`), with raphael-rag connecting to Qdrant over localhost (`http://localhost:6333`). This avoids network hops for the embedding-heavy workload and keeps the attack surface minimal. The raphael-rag service exposes its API on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether it exists and creates it with `VectorParams(size=384, distance=Distance.COSINE)` if not. All documents are stored as `PointStruct` objects with their embedding vectors and metadata.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/index` | POST | Ingest documents (optionally reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and a `reset` flag. When `reset` is true, the collection is cleared before re-indexing.

### sync_rag.py — Index Builder

The `sync_rag.py` script in **lab-runner** is the primary client that populates the index. It collects documents from three sources:

| Source | Location | File Types |
|--------|----------|------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Key behaviors:

- **Incremental updates**: A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks file digests. Only changed or new files are re-indexed.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Redaction**: All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.
- **Wiki collection**: OtterWiki documents are fetched over SSH from the wiki host (`WIKI_HOST`, defaulting to Orin Nano at `192.168.1.116`) and tagged with source `"otterwiki"`.
- **Stale deletion**: Files that previously existed but are now removed from the repos are detected and deleted from the Qdrant collection via `FilterSelector`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `orin` (`192.168.1.128`) | 6333 | HTTP |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 | HTTP |

raphael-rag connects to Qdrant via `localhost:6333` — no external exposure needed for the database itself. The RAG API on port 8002 is consumed by lab-runner's `sync_rag.py` and by the Raphael assistant at query time.

### Environment Variables

From `config.py`:

- **`RAG_URL`** — defaults to `http://192.168.1.128:8002` (Orin host)
- **`WIKI_HOST`** — defaults to Orin Nano (`192.168.1.116`), used for SSH-based wiki document collection

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Templates `server.py` with the correct `qdrant_port` and `rag_root` variables.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration scenarios, also templating the RAG server configuration with the appropriate Qdrant connection details.

### Dependencies

The raphael-rag service requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (ONNX-based, no PyTorch dependency)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — Request/response model validation

The `BAAI/bge-small-en-v1.5` model is downloaded on first run and cached at `/opt/raphael-rag/cache`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web applications (FastAPI's underlying protocol). |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence, optimized for retrieval tasks. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 1 − cosine_similarity. Values closer to 0 mean more similar. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning so similar texts produce similar vectors. |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and documentation. |
| **Fastembed** | A lightweight Python library for generating text embeddings using ONNX Runtime (no heavy ML frameworks needed). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:55 PM EST.*
