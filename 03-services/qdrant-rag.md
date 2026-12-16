# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag  │────▶│  Qdrant DB     │   │
│  │  :8002        │     │  :6333         │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                  │
└──────────┼─────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at app startup and creates the collection only if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviors:

- **Skip directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets
- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed
- **Deletion detection**: Files removed from repos are identified and purged from the Qdrant collection
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents

Wiki documents are fetched via SSH to `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

From `config.py`:

- `ORIN_HOST` — defaults to `agx-orin.home`
- `RAG_URL` — defaults to `http://{ORIN_HOST}:8002`
- `WIKI_HOST` — defaults to `ORIN_NANO_HOST` (`orin-nano.home`)

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services; includes raphael-rag server code templating with `qdrant_port` as a variable

Both playbooks template the `server.py` file, substituting the Qdrant port and cache path at deploy time.

### Dependencies

The raphael-rag server requires:

- `fastapi` — ASGI framework
- `qdrant-client` — Qdrant Python client
- `fastembed` — Embedding model runtime (ONNX-based)
- `pydantic` — Request/response models

The sync pipeline (`sync_rag.py`) uses only standard library modules (`hashlib`, `urllib.request`, `json`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and redaction.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from repos and wiki
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`
3. raphael-rag embeds each document using BGE-small-en-v1.5
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection
5. At query time, the search endpoint embeds the query and performs cosine similarity search against Qdrant

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data |
| **ASGI** | Asynchronous Server Gateway Interface — Python's async web server standard (used by FastAPI) |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI Intelligence |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction |
| **Embedding** | A fixed-size numerical vector representing the semantic meaning of text |
| **FastAPI** | A modern Python web framework for building APIs with automatic validation and docs |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models enabling fast inference |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection |
| **Sidecar** | A companion service running alongside another service, providing supplementary functionality |
| **Upsert** | Update or insert — write a record if it exists (update) or doesn't (create) |
| **Vector similarity search** | Finding the most semantically similar documents by comparing embedding vectors |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:14 PM EST.*
