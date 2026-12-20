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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Files that existed in the previous hash cache but no longer appear in the repo are sent as deletions to Qdrant.
- **Wiki collection**: OtterWiki docs are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` (localhost only) |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` is `agx-orin.home`. The Qdrant client inside `server.py` connects to `http://localhost:6333`, meaning Qdrant is not exposed externally.

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in `homelab-iac/playbooks/`. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains raphael-rag templates, indicating the service was migrated to the Orin Nano at some point. The playbook templates use Jinja2 variables like `{{ rag_root }}` and `{{ qdrant_port }}` for flexible deployment paths.

### Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant server running on port 6333
- **Model files**: Downloaded automatically by `fastembed` on first run and cached locally

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **FastEmbed** | A lightweight Python library for generating text embeddings, wrapping ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Sidecar** | A companion service running alongside a main application, providing a specific capability (here, RAG search). |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic docs. |
| **Pydantic** | A Python data validation library using type hints; used to define request/response models. |
| **Vector embedding** | A numerical representation (array of floats) of text that captures semantic meaning, enabling similarity search. |
| **Incremental sync** | Only processing files that changed since the last run, rather than re-indexing everything. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:10 AM EST.*
