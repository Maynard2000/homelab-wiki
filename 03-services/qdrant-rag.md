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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors optimized for English-language semantic search. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to align with the BGE asymmetric retrieval convention.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---------|-------|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at module load and creates the collection only if it doesn't already exist, making startup idempotent.

### API Models (Pydantic)

| Model | Fields | Purpose |
|-------|--------|---------|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | query text + top-k | Semantic search request |

### sync_rag.py — Document Collection

The sync script gathers documents from three sources:

| Source | Method | Filter |
|--------|--------|--------|
| `homelab-iac` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem walk | Same extensions |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` | `*.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Files `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by `source:path` and hashed with SHA-256 (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest changed are sent to the `/index` endpoint. Deleted documents (keys present in the previous hash cache but absent from the current scan) are tracked and removed from the vector store. A `--reset` flag forces a full re-index.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---------|------|----------|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

| Variable | Default | Role |
|----------|---------|------|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Model cache dir |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Provisions raphael-rag on the Orin host (installs dependencies, sets up the FastAPI app, ensures Qdrant is running).
- **`migrate-tier0-to-orin-nano.yml`** — Contains a template of the raphael-rag server code parameterized with `{{ rag_root }}` and `{{ qdrant_port }}`, used during tier migrations to redeploy the RAG stack on a new node.

### Typical Workflow

1. Qdrant starts on Orin (systemd or container), listening on `:6333`.
2. raphael-rag starts, loads the BGE model, connects to Qdrant, and ensures the collection exists.
3. `sync_rag.py` is invoked (manually or via scheduler) from lab-runner. It collects, diffs, and pushes documents to `POST /index`.
4. At query time, the Raphael assistant calls `POST /search` on raphael-rag, which embeds the query, searches Qdrant, and returns relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to ground responses in factual data. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional embeddings and returns the nearest neighbors to a query vector. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose the `/index` and `/search` endpoints. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors (range 0–2). Values near 0 mean high similarity. Preferred for normalized text embeddings. |
| **SHA-256** | A cryptographic hash function. Used here (truncated to 16 chars) to detect file changes without storing full content. |
| **Sidecar** | A lightweight companion service deployed alongside another service. raphael-rag is a sidecar to the main Raphael assistant. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. `ensure_collection()` is idempotent. |
| **lab-runner** | The homelab automation node that executes sync scripts, playbooks, and scheduled tasks. |
| **OtterWiki** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:36 PM EST.*
