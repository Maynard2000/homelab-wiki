# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

The Qdrant Vector DB and **raphael-rag** sidecar form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings; raphael-rag is a FastAPI application co-located with it, handling document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`), with raphael-rag connecting to Qdrant over localhost (`http://localhost:6333`). This avoids network hops for the embedding-heavy workload and keeps the attack surface minimal. The raphael-rag service exposes its API on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using **cosine distance**. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with BGE's asymmetric retrieval convention.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup if it does not already exist:

| Setting | Value |
|---|---|
| Collection | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

### Document Sources & Sync Logic

`sync_rag.py` gathers documents from three origins:

| Source | Path / Method | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | SSH to `WIKI_HOST` | `.md` only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose digest has changed—or all documents on a `reset=True` run—are sent to the `/index` endpoint. Stale entries (keys present in the previous hash cache but absent from the current document set) are collected and deleted from Qdrant via a `FilterSelector`.

### API Models (Pydantic)

The raphael-rag server defines these request schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs` (list of `DocItem`), `reset` (bool, default `False`)
- **`SearchReq`** — query text and optional top-k parameter

## Deployment & Wiring

### Ports

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant DB | `orin` (`192.168.1.128`) | 6333 | HTTP |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 | HTTP |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002` and can be overridden via `.env`. The `WIKI_HOST` variable (defaulting to `ORIN_NANO_HOST` / `192.168.1.116`) controls where `sync_rag.py` SSHes to collect OtterWiki markdown files from `/opt/otterwiki/app-data/repository`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. It templates `server.py` with the correct `qdrant_port` and `rag_root` variables, ensuring the Qdrant client connects to `http://localhost:<qdrant_port>`.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services to the Orin Nano. It includes the same raphael-rag server template, parameterized for the target host's Qdrant port.

### Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. The `TextEmbedding` model (`BAAI/bge-small-en-v1.5`) is loaded at import time.
3. `ensure_collection()` runs at startup, creating `homelab_knowledge` in Qdrant if missing.
4. The FastAPI app begins serving on port 8002.
5. `sync_rag.py` (invoked by the lab-runner) POSTs documents to `/index`, which embeds and upserts them into Qdrant.

### Operational Notes

- The sync tool is idempotent: repeated runs with no file changes result in zero documents being re-indexed.
- A full reset (`reset=True`) clears the hash cache and re-indexes everything, useful after model or collection changes.
- The `qdrant_storage` directory is excluded from document collection to prevent the vector database's own storage files from being indexed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and allows fast nearest-neighbor queries. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **fastembed** | A Python library for running embedding models locally with minimal dependencies, used here to generate vectors without a GPU server. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:36 PM EST.*
