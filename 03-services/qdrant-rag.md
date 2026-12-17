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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following BGE best practices.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — Accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — Accepts a search query, embeds it with the BGE query prefix, and returns the top-k most similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Key behaviors:

- **Incremental updates**: A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks document digests. Only new or changed files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Files that previously existed but are now gone are removed from the Qdrant index via `FilterSelector`.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed to the network. raphael-rag is the sole entry point, reachable by the lab-runner's sync tool and the Raphael assistant.

### Ansible Playbooks

Deployment is managed through the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook:

1. Installs Qdrant and its systemd service on the Orin host.
2. Deploys the raphael-rag FastAPI application to `/opt/raphael-rag/`.
3. Sets up the `FASTEMBED_CACHE_PATH` and model download.
4. Configures the Qdrant client to connect via `http://localhost:{{ qdrant_port }}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting the migration of tier-0 services. It templates the same FastAPI app structure with configurable `qdrant_port`.

### Running the Sync

The sync is triggered from the lab-runner via the `sync_rag` tool. It can be invoked with or without the `reset` flag:

```bash
# Incremental sync (default)
python -m tools.sync_rag

# Full rebuild
python -m tools.sync_rag --reset
```

The tool resolves the RAG node label from `inventory.json` for logging, then POSTs the batch of changed documents to `{RAG_URL}/index`.

### Data Flow Summary

1. **sync_rag.py** collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. **raphael-rag** embeds each document chunk using `BAAI/bge-small-en-v1.5`.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to `/search`, which returns semantically relevant context for LLM prompt augmentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search rather than exact-match lookups. |
| **Qdrant** | The open-source vector database used in this homelab to store document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation and async support. |
| **Sidecar** | A companion service deployed alongside a

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:52 PM EST.*
