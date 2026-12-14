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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries for better retrieval accuracy, following BGE best practices.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup via `ensure_collection()`. It is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text`). Supports a `reset` flag to wipe and rebuild the collection.
- **`/search`** — accepts a `SearchReq` payload and returns semantically matching documents from the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current set and removed from the collection. A `reset=True` flag forces a full rebuild.

### Wiki Collection

OtterWiki documents are fetched over SSH from the wiki host (defaults to `orin-nano.home` per `WIKI_HOST` in `config.py`). A remote Python one-liner walks the repository directory, reads all `.md` files, and returns them as JSON. The results are redacted locally before indexing.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | Orin |

### Ansible Playbooks

Two playbooks handle deployment on Orin:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI app to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Environment Variables

Key configuration in `config.py`:

| Variable | Default | Purpose |
|---|---|---|
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |

### Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant vector DB running locally on Orin
- **SSH access**: lab-runner must reach the wiki host for OtterWiki document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as vectors and finds the closest matches using distance metrics like cosine similarity. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is a lightweight English model producing 384-dimension vectors. |
| **fastembed** | A Python library that provides a simple interface to run embedding models (like BGE) locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower = more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes efficiently. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **Embedding** | A numerical vector representation of text that captures semantic meaning. Similar texts produce similar vectors. |
| **OtterWiki** | A lightweight wiki engine used in the homelab (`wiki.home`) for documentation. Its markdown pages are indexed into the RAG knowledge base. |
| **Playbook** | An Ansible automation script (YAML) that defines steps for deploying or configuring services across hosts. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:59 PM EST.*
