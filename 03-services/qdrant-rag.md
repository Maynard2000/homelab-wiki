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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup via `ensure_collection()` with these parameters:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to `/index`.
- **Deletion detection**: Documents present in the previous hash cache but absent from the current scan are removed from Qdrant.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API |
| `ORIN_HOST` | `agx-orin.home` | Host running RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Playbooks

The `deploy-orin-rag.yml` playbook handles deployment to the Orin host. The `migrate-tier0-to-orin-nano.yml` playbook contains the raphael-rag server template used during tier migrations, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Dependencies

raphael-rag requires:

- **FastAPI** — web framework
- **fastembed** — embedding model runtime
- **qdrant-client** — Qdrant Python SDK
- **pydantic** — request/response models

The sync pipeline on lab-runner uses only standard library modules (`hashlib`, `urllib.request`, `json`, `pathlib`) plus the internal `_exec` module for SSH and redaction.

### Data Flow Summary

1. `sync_rag.py` scans repos and wiki for eligible files.
2. Files are redacted, hashed, and diffed against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document chunk using BGE-small-en-v1.5.
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
6. Deleted documents are removed via filter-based deletion.
7. At query time, the Raphael assistant sends search requests to `/search`, receiving semantically relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **fastembed** | A Python library by Qdrant for running embedding models locally without heavy dependencies like PyTorch. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Range 0–2; lower means more similar. |
| **Sidecar** | A companion service deployed alongside a main application to handle a specific concern (here, embedding and retrieval). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:27 AM EST.*
