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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for improved retrieval accuracy — a best practice for BGE models.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist:

```python
qdrant.create_collection(
    "homelab_knowledge",
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)
```

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection first.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|--------|----------|------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (truncated to 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed from Qdrant via `FilterSelector` with `FieldCondition` match filters. A `reset=True` flag forces a full rebuild.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (configured via `WIKI_HOST`, defaulting to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, serializes them as JSON, and returns them to the lab-runner for redaction and indexing.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---------|------|----------|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | Wiki SSH target |

### Ansible Playbooks

Deployment is handled by `deploy-orin-rag.yml`, which templates the `server.py` file onto the Orin host with the correct Qdrant port and RAG root path. The playbook also handles the migration path from older hosts via `migrate-tier0-to-orin-nano.yml`, which rewrites the same server configuration for the Orin Nano environment.

### Key Dependencies

- **FastAPI** — web framework for the sidecar API
- **fastembed** — lightweight embedding library (ONNX-based, no PyTorch)
- **qdrant-client** — Python client for Qdrant operations
- **pydantic** — request/response schema validation

The service is designed as a lightweight sidecar: no GPU is required for embedding generation, and the entire model footprint is small (bge-small-en-v1.5 is ~33 MB). This makes it suitable for resource-constrained edge devices like the Orin.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucinations. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs, known for speed and automatic documentation. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX models without heavy dependencies like PyTorch. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **bge-small-en-v1.5** | A compact English embedding model (384 dimensions) optimized for speed on CPU/edge hardware. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction, 1 = orthogonal. |
| **Embedding** | A fixed-length numerical vector representation of text that captures semantic meaning. |
| **Sidecar** | A lightweight companion service running alongside another application, providing supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit (64 hex character) fingerprint of data. |
| **FilterSelector** | A Qdrant API construct for targeting specific points (documents) by metadata field conditions. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling fast inference across platforms

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:58 PM EST.*
