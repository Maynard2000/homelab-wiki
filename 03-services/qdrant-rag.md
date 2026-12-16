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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` — a convention required by the BGE model family for asymmetric retrieval.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic query |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection. The `/search` endpoint accepts a `SearchReq` body for semantic similarity queries.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` in repo |

Key behaviours:

- **Skip directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental hashing**: SHA-256 digests (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest changed (or that are new) are sent to the `/index` endpoint.
- **Deletion detection**: Files removed from the repos are identified by comparing previous hashes against current state and deleted from the Qdrant collection.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The `RAG_URL` variable in `config.py` defaults to `http://agx-orin.home:8002`. The `WIKI_HOST` variable (used by `sync_rag.py` to SSH and collect OtterWiki markdown) defaults to the Orin Nano host (`orin-nano.home`).

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook provisions the raphael-rag FastAPI application on the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Qdrant**: Running locally on port 6333 on the same host
- **Model cache**: Pre-seeded or downloaded on first run to `/opt/raphael-rag/cache`

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from repos and wiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using BAAI/bge-small-en-v1.5 (384-dim).
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a semantic search request to `/search`, receives ranked results, and injects them into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **BAAI/bge-small-en-v1.5** | A small embedding model from the Beijing Academy of AI. Produces 384-dimensional vectors optimised for English retrieval tasks. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Range 0–2; lower means more similar. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing short digests. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (YAML, Python) rather than manual setup. |
| **OtterWiki** | A lightweight wiki engine used in

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:03 PM EST.*
