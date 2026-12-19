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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy — a best practice for BGE models. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts an `IndexReq` containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the entire collection is wiped before re-indexing.
- **`POST /search`** — accepts a `SearchReq` and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental sync:** SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed. Deleted files are detected and removed from the collection.
- **Reset mode:** Passing `reset=True` forces a full re-index and clears the hash cache.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable over the LAN for sync operations from lab-runner.

### Ansible Playbooks

Deployment is managed through the `homelab-iac` Ansible playbooks:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services. Contains templated raphael-rag server code that uses `{{ rag_root }}` and `{{ qdrant_port }}` variables, allowing flexible deployment paths and port assignments.

### Running the Sync

The sync is invoked as a tool from the lab-runner agent:

```bash
# Incremental sync (only changed docs)
python -m tools.sync_rag

# Full reset (re-index everything)
python -m tools.sync_rag --reset
```

The tool resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for human-readable logging.

### Data Flow Summary

1. `sync_rag.py` collects `.md`/`.yaml`/`.yml`/`.py` files from three repos.
2. Text is redacted, hashed, and diffed against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` (384-dim vectors).
5. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
6. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query with the BGE prefix and performs cosine similarity search against Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling semantic similarity search. |
| **Qdrant** | The open-source vector database used here; stores document embeddings and performs fast approximate nearest-neighbor search. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin). |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **BGE** | BAAI General Embeddings

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:31 AM EST.*
