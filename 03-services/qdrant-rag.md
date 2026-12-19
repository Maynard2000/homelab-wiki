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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The collection is created automatically on startup if it does not already exist (`ensure_collection()`).

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Key behaviours:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Stale keys (documents that no longer exist in the source) are identified and removed from the index.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports & URLs

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 |
| Router (for context) | `orin-nano.home` | 8085 |

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`.

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API URL |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents from three sources.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends search requests to `/search`, which returns semantically relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | Vector Database — a database optimized for storing and searching high-dimensional vector embeddings by similarity. |
| **Qdrant** | The open-source vector similarity search engine used as the storage backend for document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **Sidecar** | A lightweight service running alongside another service (here, alongside the LLM inference stack) to provide supplementary functionality. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the compact English variant producing 384-dimension vectors. |
| **Cos

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:07 PM EST.*
