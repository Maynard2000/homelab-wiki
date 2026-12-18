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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors stored in Qdrant with cosine distance. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for improved retrieval accuracy. The model cache is stored at `/opt/raphael-rag/cache`.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration is:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI server exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query string, embeds it, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` files |

Key behaviors:

- **Incremental hashing**: A SHA-256 digest (first 16 chars) of each document's text is cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed since the last run are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and credentials.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Stale deletion**: Documents that no longer exist in the source repos are removed from the Qdrant collection.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host where services run |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network.

### Deployment Playbook

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also templates the raphael-rag server code, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Data Flow

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from local repos and the OtterWiki instance (via SSH).
2. Changed documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `fastembed` (BAAI/bge-small-en-v1.5) and upserts vectors into Qdrant at `localhost:6333`.
4. When the Raphael assistant needs context, it queries `POST /search` on raphael-rag, which returns the most semantically relevant chunks from the knowledge base.

### Dependencies

- **Python packages**: `fastapi`, `fastembed`, `qdrant-client`, `pydantic`
- **External services**: Qdrant (must be running on port 6333), OtterWiki (for wiki doc collection via SSH)
- **File system**: `/opt/raphael-rag/cache` for the embedding model cache on Orin

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A numerical representation (array of floats) of text that captures its semantic meaning. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Sidecar** | A companion service that runs alongside another application (here, alongside the Raphael assistant) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function. Used here to detect document changes by comparing content digests. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **SSH** | Secure Shell — a protocol for remote command execution over an encrypted connection, used to fetch wiki documents. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:05 PM EST.*
