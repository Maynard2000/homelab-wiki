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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with BGE's asymmetric retrieval design.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI server exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k most similar documents from the collection.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

To avoid re-embedding unchanged files, `sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Each document's text is hashed (first 16 hex characters), and only documents whose digest has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing the current key set against the previous hash cache, and stale vectors are removed from Qdrant via a `FilterSelector`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |
| sync_rag.py | lab-runner | — | outbound HTTP |

Qdrant listens on port 6333 but is only accessed from localhost on Orin, so it is not exposed to the network. raphael-rag on port 8002 is reachable from the lab-runner and other homelab nodes. The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs the raphael-rag application to the configured `rag_root` directory on Orin.
2. Sets up the FastAPI server with the correct `FASTEMBED_CACHE_PATH` and `qdrant_port` variables.
3. Ensures the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar server definition, reflecting a migration path where the RAG sidecar was considered for the Orin Nano tier.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It supports two modes:

- **Incremental** (default): only changed or new documents are indexed; deleted documents are purged.
- **Full reset** (`reset=True`): the entire collection is rebuilt from scratch.

The sync function resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` on the lab-runner, providing human-readable logging.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **FastAPI** | A modern Python web framework for building APIs, used to serve the raphael-rag endpoints. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning for similarity search. |
| **Sidecar**

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:21 AM EST.*
