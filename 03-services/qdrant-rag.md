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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary request models:

- **`/index`** — accepts an `IndexReq` containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.
- **`/search`** — accepts a `SearchReq` for semantic query against the indexed vectors.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method | Path |
|---|---|---|
| homelab-iac | Local filesystem scan | `~/homelab-iac` |
| lab-runner | Local filesystem scan | `~/lab-runner` |
| OtterWiki | SSH to `WIKI_HOST` | `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text passes through `redact_text()` before indexing
- **Incremental sync:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed.
- **Deletion tracking:** Stale keys (files removed from source) are detected and deleted from the Qdrant collection.
- **Reset mode:** Passing `reset=True` forces a full re-index of all documents.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Playbooks

The `deploy-orin-rag.yml` playbook handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct `qdrant_port` variable and sets up the FastAPI application with the embedding model and Qdrant client. The `migrate-tier0-to-orin-nano.yml` playbook contains a similar inlined server definition used during the migration of tier-0 services to the Orin Nano platform.

### Data Flow

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from all three sources.
2. Changed documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `fastembed` (BAAI/bge-small-en-v1.5) and upserts the resulting 384-dim vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix), performs a cosine similarity search against Qdrant, and returns the top-matching document chunks.

### Dependencies

- **Python packages:** `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External services:** Qdrant (vector DB), OtterWiki (wiki content via SSH)
- **File system:** `/opt/raphael-rag/cache` for model weights; `~/.cache/raphael_rag_hashes.json` for sync state

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **TLD** | Top-Level Domain (not used here, but often confused with TLA). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like RAG, API, or DB. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **DB** | Database — a system for storing and retrieving structured or unstructured data. |
| **SHA-256** | Secure Hash Algorithm (256-bit) — a cryptographic hash function used here to detect file changes by comparing content digests. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for raphael-rag due to its async support and automatic documentation. |
| **Pydantic** | A Python data validation library used by FastAPI to define and validate request/response models. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:28 AM EST.*
