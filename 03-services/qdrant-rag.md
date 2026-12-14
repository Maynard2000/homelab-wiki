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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on lab-runner and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | Remote via SSH | `.md` |

Key behaviors:

- **Incremental hashing**: A SHA-256 digest (first 16 hex chars) of each document's text is cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed (or that are new) are sent to the `/index` endpoint.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are identified as stale and removed from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping sensitive content.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable by lab-runner for sync operations.

### Ansible Playbooks

Deployment is managed through the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook also handles the initial Qdrant collection setup.

A migration playbook (`migrate-tier0-to-orin-nano.yml`) contains a similar templated version of the server, indicating the RAG stack was migrated to the Orin Nano tier at some point.

### Running Sync

The `sync_rag.py` script is invoked from the lab-runner toolchain. It can be called with `reset=True` to force a full re-index (wiping and rebuilding the collection), or without arguments for an incremental update that only pushes changed documents.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. 0 = identical direction, 1 = orthogonal. |
| **Sidecar** | A companion service running alongside another service (here, alongside Qdrant) to add functionality. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **SSH** | Secure Shell — a protocol for remote command execution, used to fetch wiki documents. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, enabling cross-platform inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:05 AM EST.*
