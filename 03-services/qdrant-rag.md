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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality — a standard technique for BGE models. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the collection `homelab_knowledge` if it doesn't already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document is hashed with SHA-256 (first 16 hex chars). Only documents whose hash changed since the last run are sent to `/index`. A hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. Deleted files are detected and removed from the index. All text passes through `redact_text()` before indexing to strip secrets.

The `RAG_URL` is resolved from `config.py` (default: `http://agx-orin.home:8002`), and the sync tool labels the target node by cross-referencing `inventory.json` on lab-runner.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network for sync operations.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains raphael-rag setup logic, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Running Sync

The sync is invoked as a tool within the lab-runner framework:

```python
from tools.sync_rag import run
run(reset=False)  # incremental update
run(reset=True)   # full rebuild
```

A `reset=True` call clears the hash cache and re-indexes all documents from scratch, useful after model changes or collection schema updates.

### Data Flow Summary

1. `sync_rag.py` collects `.md`/`.yaml`/`.yml`/`.py` files from repos and wiki
2. Text is redacted, hashed, and diffed against the local cache
3. Changed/new docs are POSTed to `http://agx-orin.home:8002/index`
4. raphael-rag embeds each chunk with `bge-small-en-v1.5` (384 dims)
5. Vectors are upserted into Qdrant's `homelab_knowledge` collection
6. At query time, the LLM tool calls `/search` with the user's question
7. Top-k results are injected into the prompt as context

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve accuracy and reduce hallucination. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Qdrant** | An open-source vector database optimized for similarity search on high-dimensional embeddings. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Sidecar** | A companion service running alongside another service on the same host, providing auxiliary functionality. |
| **SHA-256** | A cryptographic hash function used here to detect file changes efficiently. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:20 PM EST.*
