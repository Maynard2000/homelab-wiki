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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following BGE best practices.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviours:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Stale keys (documents that no longer exist in the source) are identified and removed from the index.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` at `/opt/otterwiki/app-data/repository`, reading all `.md` files recursively.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

The `RAG_URL` is set in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

Where `ORIN_HOST` defaults to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also handles the `migrate-tier0-to-orin-nano.yml` migration path, which similarly templates the server code with the correct host-specific values.

### Startup Sequence

1. Qdrant starts and listens on `localhost:6333`.
2. raphael-rag starts, instantiates the `TextEmbedding` model (loading from cache), and connects to Qdrant via `QdrantClient(url="http://localhost:6333")`.
3. `ensure_collection()` runs at import time, creating `homelab_knowledge` if absent.
4. The FastAPI app begins serving on port 8002.
5. `sync_rag.py` is invoked manually or on schedule from lab-runner to populate the index.

### Key File Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-rag/cache` | fastembed model cache |
| `~/.cache/raphael_rag_hashes.json` | Sync hash cache |
| `/opt/otterwiki/app-data/repository` | Wiki source (remote) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search. |
| **Qdrant** | The open-source vector database used here; stores document embeddings and performs cosine-similarity lookups. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` is the compact English variant. |
| **SHA-256** | A cryptographic hash function; here used to detect whether a document's content has changed since the

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:08 AM EST.*
