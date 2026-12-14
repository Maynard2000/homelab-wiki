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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection before inserting.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its `source` + `path` and hashed with a truncated SHA-256 digest (first 16 hex characters). The hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Deleted files—those present in the previous hash cache but absent from the current scan—are also tracked and removed from the Qdrant collection via a `FilterSelector`-based delete. A `reset=True` flag bypasses the cache entirely and re-indexes everything.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, which defaults to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for all `.md` files, serialises them as JSON, and returns the payload. The SSH call uses a 12-second timeout with a 4-second connect timeout.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This is the primary deployment playbook for the RAG sidecar.
- **`migrate-tier0-to-orin-nano.yml`** — A migration playbook that also provisions raphael-rag components. It templates the server code with the correct `qdrant_port` variable and sets `FASTEMBED_CACHE_PATH` to `{{ rag_root }}/cache`.

### Environment Variables

The key configuration variable in `config.py` is:

```
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

Where `ORIN_HOST` defaults to `agx-orin.home`. This URL is consumed by `sync_rag.py` to construct the index endpoint (`{RAG_URL}/index`).

### Dependencies

raphael-rag requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (downloads and caches the BGE model)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — Request/response model validation

### Running sync_rag.py

The sync tool is invoked from the lab-runner environment. It can be called with `reset=True` for a full rebuild or left to run incrementally. Output is a summary string indicating how many documents were indexed, skipped, or deleted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web servers, used by FastAPI. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; 1 − cosine_similarity is used here, where smaller values mean more similar. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning for similarity comparison. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic validation via Pydantic. |
| **FilterSelector** | A Qdrant client construct used to delete points matching a specific filter (e.g., by source and path). |
| **SHA-256** | A cryptographic hash function; here used (truncated) to detect document changes between sync runs. |
| **Sidecar** | A companion service deployed alongside another service (here

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:53 PM EST.*
