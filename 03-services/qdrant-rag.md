# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance | Cosine |
| Collection | `homelab_knowledge` |

The `ensure_collection()` function runs at startup and creates the collection if it doesn't already exist.

### API Models (Pydantic)

The FastAPI app defines these request schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs: List[DocItem]`, `reset: bool = False`
- **`SearchReq`** — used for semantic search queries

### sync_rag.py — Document Collection

The sync tool gathers documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local `rglob` scan |
| `lab-runner` repo | Local `rglob` scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets never enter the vector store.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Computes a 16-character hex digest for every document.
2. Compares against the previous cache.
3. Only sends **changed or new** documents to `/index`.
4. Detects **deleted** files (keys present in old cache but absent in new) and removes them from Qdrant.

A `reset=True` flag forces a full re-index, clearing all prior state.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

From `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

The `RAG_URL` is consumed by `sync_rag.py` to build the index endpoint:

```python
RAG_INDEX_URL = f"{RAG_URL.rstrip('/')}/index"
```

### Ansible Playbooks

Two playbooks handle deployment to the Orin Nano / Orin hosts:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI sidecar.
- **`migrate-tier0-to-orin-nano.yml`** — Migrates tier-0 services (including RAG) to the Orin Nano.

Both playbooks template the `server.py` file with Jinja2 variables like `{{ rag_root }}` and `{{ qdrant_port }}`, allowing flexible port and path configuration across environments.

### Wiki Document Collection

The OtterWiki source is pulled via SSH. The script runs a remote Python one-liner on `WIKI_HOST` (defaults to `orin-nano.home`) that reads all `.md` files from `/opt/otterwiki/app-data/repository`, serializes them as JSON, and returns them over SSH. The timeout is 12 seconds with a 4-second connect timeout.

### Typical Workflow

1. Qdrant starts on Orin, listening on `:6333`.
2. raphael-rag starts, connects to Qdrant, ensures the collection exists.
3. `sync_rag.py` runs on lab-runner, collects docs, diffs against cache, POSTs to `http://agx-orin.home:8002/index`.
4. Raphael assistant queries `http://agx-orin.home:8002/search` for semantic retrieval during conversations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range 0–2; lower means more similar. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **Sidecar** | A companion service that runs alongside another service, providing supplementary functionality (here: embedding + search for the assistant). |
| **Pydantic** | A Python data validation library using

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:20 AM EST.*
