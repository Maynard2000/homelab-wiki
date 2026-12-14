# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality — a standard technique for BGE models.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` files |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to `/index`.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are identified as stale and removed from the index.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin node. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG) to the Orin Nano. Templates the `server.py` with the correct `qdrant_port` variable and `rag_root` path.

### Service Dependencies

```
sync_rag.py (lab-runner)
  └─▶ raphael-rag :8002 (Orin)
        └─▶ Qdrant :6333 (Orin, localhost)
              └─▶ fastembed model cache (/opt/raphael-rag/cache)
```

The sync pipeline depends on SSH access to `WIKI_HOST` for OtterWiki document collection. The `run_ssh` helper uses configurable timeouts (12s command, 4s connect) to avoid blocking on unreachable hosts.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from three sources.
2. Changed/new docs are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via fastembed.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the search endpoint embeds the query (with BGE prefix) and returns the top-k similar vectors from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **Embedding** | A fixed-size numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. 0 = identical direction; 1 = orthogonal. Lower is more similar. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **BAAI/bge-small-en-v1.5** | A compact embedding model from the Beijing Academy of AI. Produces 384

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:30 AM EST.*
