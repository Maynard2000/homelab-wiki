# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors with cosine distance as the similarity metric. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic request schemas:

- **`IndexReq`** — accepts a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` boolean to wipe and rebuild the collection.
- **`SearchReq`** — accepts a query string for semantic search against the indexed documents.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | SSH to `WIKI_HOST` | `.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files such as `inventory.json` and `static/sw.js` are also skipped. All document text is passed through `redact_text()` before indexing to strip sensitive content.

### Incremental Sync & Hash Cache

Each document is identified by a composite key and hashed with SHA-256 (truncated to 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are newly added — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current collection) are detected and removed. A `reset=True` flag forces a full rebuild.

### Wiki Document Collection

OtterWiki documents are fetched via SSH. The script runs a Python one-liner on the remote host that walks `/opt/otterwiki/app-data/repository`, collects all `.md` files, and returns them as JSON. The `WIKI_HOST` variable defaults to the Orin Nano host (`192.168.1.116`).

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | network |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing at the Orin host. The `WIKI_HOST` defaults to the Orin Nano (`192.168.1.116`). Both are overridable via `.env`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the homelab-iac repository. This playbook templates the `server.py` file onto the Orin host, substituting Jinja2 variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also handles the Qdrant service setup and ensures the FastAPI application is running.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar templated version of the raphael-rag server code, used during the migration of tier-0 services to the Orin Nano. This version parameterizes the Qdrant URL via `{{ qdrant_port }}` rather than hardcoding it.

### Running the Sync

The `sync_rag.py` tool is invoked from the lab-runner. It can be called with `reset=True` for a full index rebuild or without arguments for an incremental update. The tool resolves the RAG node label by cross-referencing the `RAG_URL` hostname against `inventory.json` on the lab-runner, providing human-readable output about which node is being targeted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional embeddings. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings, used as the runtime for the BGE model. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; 0 means identical direction. |
| **SHA-256** | A cryptographic hash function used here to detect document changes between sync runs. |
| **Sidecar** | A companion service running alongside another service (here, alongside the Raphael assistant) to provide supplementary functionality. |
| **Pydantic** | A Python data validation library used

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:30 AM EST.*
