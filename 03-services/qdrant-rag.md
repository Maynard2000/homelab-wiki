# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix string — `"Represent this sentence for searching relevant passages: "` — is prepended to the query text before embedding, following BGE best practices for asymmetric retrieval.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus an optional `reset` boolean (wipes the collection before re-indexing).
- **`SearchReq`** — used for semantic search queries against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` to strip secrets before indexing. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but no longer on disk) are also identified and removed from the Qdrant collection.

The `reset` flag forces a full re-index: all documents are sent regardless of hash, and the collection is wiped first.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin LAN |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing at the Orin host. The `WIKI_HOST` variable (used by `sync_rag.py` to SSH and pull OtterWiki markdown) defaults to the Orin Nano host (`192.168.1.116`).

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin Nano (the playbook name references the original Nano target; the service now runs on Orin). It templates the server script with the correct `qdrant_port` and `rag_root` variables.
- **`migrate-tier0-to-orin-nano.yml`** — a migration playbook that also provisions the RAG sidecar, ensuring the `FASTEMBED_CACHE_PATH`, collection setup, and Qdrant client connection are correctly configured on the target host.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://192.168.1.128:8002/index`.
3. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant via cosine similarity, and returns the top-matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **fastembed** | A Python library that runs embedding models locally (no API calls), used by raphael-rag for on-device vectorization. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more similar. |
| **Sidecar** | A companion service that runs alongside a main application, providing a supporting function (here, semantic search). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **Upsert** | A database operation that inserts a record if it's new, or updates it if it already exists. |
| **Play

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:16 PM EST.*
