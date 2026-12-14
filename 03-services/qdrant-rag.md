# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on first startup if it does not already exist:

```python
qdrant.create_collection(
    COLLECTION,
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)
```

### API Request Models

| Model | Fields | Purpose |
|---|---|---|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | (query + params) | Semantic search request |

### sync_rag.py — Document Collection

The sync tool gathers documents from three sources:

| Source | Method | Path |
|---|---|---|
| `homelab-iac` | Local filesystem scan | `~/homelab-iac` |
| `lab-runner` | Local filesystem scan | `~/lab-runner` |
| `otterwiki` | SSH to `WIKI_HOST` | `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are also excluded.

### Incremental Sync & Deletion Detection

Each document's text is hashed with SHA-256 (truncated to 16 hex characters). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or are new) are sent to the `/index` endpoint. The sync tool also detects **stale keys** — documents that existed in the previous hash cache but no longer appear in the current scan — and sends them for deletion from the Qdrant collection. A `reset=True` flag forces a full re-index.

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials are stripped from the knowledge base.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Role |
|---|---|---|---|
| Qdrant | `agx-orin.home` | `6333` | Vector DB (localhost only) |
| raphael-rag | `agx-orin.home` | `8002` | RAG API (index/search) |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Deployment is managed through two playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the `server.py` content, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Data Flow Summary

1. **sync_rag.py** runs on lab-runner, collects and redacts documents from three sources.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `fastembed` (BAAI/bge-small-en-v1.5).
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection via `qdrant_client`.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant, and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, used here to run the BGE model locally. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content for change detection. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **Orin** | NVIDIA Jetson AGX Orin — the edge AI compute module hosting both Qdr

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:46 PM EST.*
