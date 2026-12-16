# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching chunks from the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key and hashed with SHA-256 (first 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous keys against current ones and removed from the collection. A `reset=True` flag forces a full re-index.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, which defaults to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, serialises them as JSON, and returns them to the lab-runner for redaction and indexing.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | Orin |

### Environment Variables

Key variables from `config.py`:

- **`ORIN_HOST`** — defaults to `agx-orin.home`; the host running both Qdrant and raphael-rag.
- **`RAG_URL`** — defaults to `http://{ORIN_HOST}:8002`; used by `sync_rag.py` to reach the `/index` endpoint.
- **`WIKI_HOST`** — defaults to `orin-nano.home`; the OtterWiki source for document collection.

### Playbooks

The `deploy-orin-rag.yml` playbook deploys raphael-rag to the Orin Nano (or Orin) host. It templates the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The `migrate-tier0-to-orin-nano.yml` playbook handles migration of tier-0 services including the RAG stack.

### Dependencies

The Python stack requires:

- **fastapi** — web framework for the sidecar API
- **fastembed** — embedding model runtime (downloads BAAI/bge-small-en-v1.5 on first use)
- **qdrant-client** — Python client for Qdrant's REST/gRPC API
- **pydantic** — request/response model validation

On the lab-runner side, `sync_rag.py` uses only standard library modules (`hashlib`, `json`, `urllib.request`, `pathlib`) plus the internal `_exec` module for SSH and redaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Sidecar** | A lightweight companion service running alongside another service (here, alongside Qdrant) to add functionality without modifying the primary service. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic validation. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning, enabling similarity search. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:42 AM EST.*
