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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy — a technique recommended by the BGE model family. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the **`homelab_knowledge`** collection if it doesn't already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — Accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — Accepts a search query, embeds it with the BGE query prefix, and returns semantically similar documents from Qdrant.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `wiki.home` via SSH | All `.md` files |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest of each document's text.
2. Compares against the previous cache — only changed or new documents are sent to `/index`.
3. Detects stale keys (documents that no longer exist) and removes them from the Qdrant collection.
4. A `--reset` flag forces a full re-index, bypassing the hash cache.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant is bound to localhost — it is never exposed externally. Only raphael-rag's port 8002 is reachable over the network, and only from trusted lab-runner nodes.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` uses to locate the RAG API.

### Deployment Playbook

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also templates the raphael-rag server code, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache root via `{{ rag_root }}`. Both playbooks deploy the same FastAPI application structure with the `homelab_knowledge` collection and BGE embedding model.

### Sync Invocation

The sync tool is registered as `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."* It is invoked from the lab-runner toolchain and resolves the RAG node label from `inventory.json` for logging purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **BGE** | BAAI General Embeddings — a family of open-source text embedding models from the Beijing Academy of Artificial Intelligence. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Used for semantic similarity. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here (truncated to 16 hex chars) to detect file changes. |
| **Sidecar** | A companion service deployed alongside a primary service (here, alongside the LLM inference server) to provide supplementary functionality. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning, enabling similarity search. |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings with metadata filtering. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **Playbook** | An Ansible automation script defining the steps to deploy or configure a service on a target host. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:36 AM EST.*
