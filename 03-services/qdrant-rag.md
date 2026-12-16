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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at import time and creates the collection only if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag to wipe and rebuild the entire collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key and hashed with **SHA-256** (first 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed are re-indexed. Deleted files (present in the previous hash cache but absent from the current scan) are removed from Qdrant via `FilterSelector`-based point deletion. A `--reset` flag forces a full rebuild.

### Wiki Document Collection

Wiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, serialises them as JSON, and returns the payload. The SSH call uses a 12-second timeout with a 4-second connect timeout.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The key configuration variable is `RAG_URL`, set in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

This defaults to `http://agx-orin.home:8002`. The sync pipeline derives the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also handles the migration path from older hosts — see **`migrate-tier0-to-orin-nano.yml`** — which contains the same templated server code for the Orin Nano target.

### Dependencies

raphael-rag requires:

- **FastAPI** — ASGI web framework
- **fastembed** — lightweight embedding library (runs BGE models without PyTorch)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response schema validation

The sync pipeline (`sync_rag.py`) uses only standard library modules (`hashlib`, `json`, `urllib.request`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and text redaction.

### Operational Notes

- The `FASTEMBED_CACHE_PATH` must exist and be writable before first launch; the model weights are downloaded on first use.
- Qdrant must be running and reachable at `localhost:6333` before raphael-rag starts, since `ensure_collection()` executes at import time.
- The hash cache file is safe to delete to force a full re-index on the next sync run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web applications, used by FastAPI. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 1 − cosine similarity. Values near 0 mean high similarity. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning for similarity comparison. |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and OpenAPI docs. |
| **fastembed** | A lightweight Python library for generating text embeddings without heavy ML

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:28 AM EST.*
