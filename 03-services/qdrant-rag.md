# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` — a convention required by the BGE model family to distinguish query embeddings from document embeddings.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. It is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing existing points before insertion.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key of `source` + `path`. A SHA-256 digest (truncated to 16 hex characters) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed — or that are new — are sent to the `/index` endpoint. Deleted files (present in the previous hash cache but absent from the current scan) are also tracked and removed from the Qdrant collection. A `reset=True` flag bypasses the hash cache entirely for a full rebuild.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, which defaults to `ORIN_NANO_HOST`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for all `.md` files, returns them as JSON, and each entry is tagged with `source: "otterwiki"`.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

Qdrant is only accessed on localhost from raphael-rag. The raphael-rag API on port 8002 is the externally reachable endpoint, referenced by `RAG_URL` in `config.py`.

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also provisions the RAG stack, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Dependencies

raphael-rag requires:

- **FastAPI** — web framework for the sidecar API
- **fastembed** — lightweight embedding library (runs BGE models without PyTorch)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response schema validation

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Model cache dir |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents from a knowledge base and injects them into an LLM prompt to improve accuracy and reduce hallucination. |
| **TLD** | Top-Level Domain (not used here, but listed for reference). |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence, designed for strong retrieval performance. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes by comparing content digests. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; values range from 0 (identical) to 1 (opposite). Commonly used for text embeddings. |
| **Sidecar** | A lightweight companion service that runs alongside a primary application, extending its capabilities without modifying the main codebase. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic OpenAPI documentation. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models, avoiding heavy dependencies like PyTorch. |
| **qdrant-client** | The official Python SDK for interacting with a Qdr

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:28 AM EST.*
