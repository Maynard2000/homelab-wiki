# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether it exists and creates it with:

| Parameter | Value |
|-----------|-------|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

The FastAPI app exposes two primary endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

**Index request** (`IndexReq`) accepts a list of `DocItem` objects, each containing `source`, `path`, and `text` fields, plus an optional `reset` boolean to wipe and rebuild the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|--------|----------|------------|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

The sync process uses SHA-256 hashing (first 16 hex chars) to detect changes. A hash cache at `~/.cache/raphael_rag_hashes.json` tracks previously indexed documents. Only new or modified files are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from the collection.

Certain paths are excluded: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`, plus specific files like `inventory.json` and `static/sw.js`. All document text passes through `redact_text()` before indexing to strip secrets.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, outputs JSON, and parses it locally. Each document is tagged with `source: "otterwiki"`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Qdrant | `agx-orin.home` | 6333 | HTTP |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

raphael-rag connects to Qdrant via `localhost:6333` — no external exposure of the vector database is needed. The RAG API itself is consumed by the lab-runner's `sync_rag.py` and by the Raphael assistant at query time.

### Environment Variables

Key variables in `config.py`:

- **`RAG_URL`** — defaults to `http://{ORIN_HOST}:8002`
- **`ORIN_HOST`** — defaults to `agx-orin.home`
- **`WIKI_HOST`** — defaults to `ORIN_NANO_HOST` (`orin-nano.home`)

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains the raphael-rag server template, indicating the service was migrated to the Orin Nano tier at some point.

### Sync Invocation

`sync_rag.py` exposes a `run(reset=False)` function. When called:

1. Collects documents from all three sources
2. Loads previous hashes from cache
3. Identifies new/changed documents
4. Identifies deleted documents (stale keys)
5. POSTs to `{RAG_URL}/index` with the document batch
6. Updates the hash cache file

The `reset=True` flag forces a full re-index, clearing all previous state.

### Fastembed Cache

The `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache` in the deployed server. This ensures the embedding model weights are cached locally on the Orin and not re-downloaded on every restart.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors (range 0–2). Values closer to 0 mean more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes efficiently. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:11 PM EST.*
