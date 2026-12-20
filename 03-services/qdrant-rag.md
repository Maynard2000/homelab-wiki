# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors optimized for English-language semantic search. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI server defines three request/response models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (defaults to `False`). When `reset` is `True`, the collection is wiped before re-indexing.
- **`SearchReq`** — carries the query string for semantic search.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The files `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed — or that are entirely new — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current collection) are identified and removed from the Qdrant collection. A full `reset=True` rebuild bypasses the hash cache entirely.

### Wiki Collection

OtterWiki documents are fetched over SSH from the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`). A remote Python one-liner walks the repository directory, reads all `.md` files, and returns them as JSON. The sync script then redacts and indexes each document under the source label `otterwiki`.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code, substituting `{{ rag_root }}` for the installation path and `{{ qdrant_port }}` for the Qdrant connection port.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to the Orin Nano. It includes the same raphael-rag server template, ensuring the embedding model, collection configuration, and Qdrant client URL are consistently applied.

### Environment Variables

The key configuration variable is `RAG_URL`, defined in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

This defaults to `http://agx-orin.home:8002`. The sync script constructs the index endpoint as `{RAG_URL}/index`.

### Sync Execution

`sync_rag.py` is invoked as a tool within the lab-runner framework. Its `run()` function accepts a `reset` keyword argument. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."* The function collects all documents, diffs against the hash cache, and POSTs the delta to the `/index` endpoint.

### Qdrant Client Initialization

The server initializes the Qdrant client at module load time:

```python
qdrant = QdrantClient(url="http://localhost:6333")
```

The `ensure_collection()` function runs immediately after, creating the `homelab_knowledge` collection with 384-dimensional cosine-distance vectors if it does not already exist. This guarantees the collection is ready before any requests arrive.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **Qdrant** | An open-source vector similarity search engine. It stores high-dimensional embeddings and returns the most similar items to a query vector. |
| **FastAPI** | A modern Python web framework for building APIs. raphael-rag uses it to expose `/index` and `/search` endpoints. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:21 PM EST.*
