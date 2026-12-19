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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus an optional `reset` boolean (clears the collection before indexing).
- **`SearchReq`** — a query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`, and redacts sensitive text before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks file digests so only changed or new files are re-indexed. Deleted files are detected and removed from the Qdrant collection via filter-based point deletion.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |
| `ORIN_HOST` | `agx-orin.home` | Orin LLM host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner and other homelab nodes.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook provisions the raphael-rag application on the Orin host, including the FastAPI server script, the fastembed model cache, and the Qdrant connection. The playbook uses a `qdrant_port` variable for the Qdrant endpoint and templates the server script with the correct URL.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar raphael-rag setup, reflecting a migration path for moving RAG services to the Orin Nano.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It can run in two modes:

- **Incremental** (default): compares file hashes against the cache, indexes only changed/new files, and removes deleted entries.
- **Full reset** (`reset=True`): clears the entire Qdrant collection and re-indexes all documents from scratch.

The sync tool resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` on the lab-runner, providing human-readable node identification in logs.

### Data Flow Summary

1. `sync_rag.py` collects `.md`, `.yaml`, `.yml`, `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Files are redacted, hashed, and diffed against the local cache.
3. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends search requests to raphael-rag, which performs cosine-similarity lookup and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; values range from 0 (identical) to 1 (opposite). Lower means more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes efficiently. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:03 PM EST.*
