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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality with the BGE model family.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. It uses **cosine distance** for similarity scoring:

| Setting | Value |
|---|---|
| Collection | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at startup and creates the collection if it doesn't already exist.

### API Models & Endpoints

raphael-rag exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. It embeds the documents and upserts them into Qdrant.
- **`/search`** — accepts a `SearchReq` body, embeds the query, and returns the most similar vectors from the collection.

The Pydantic models (`DocItem`, `IndexReq`, `SearchReq`) enforce request validation via FastAPI's built-in schema checking.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It only indexes files with extensions `.md`, `.yaml`, `.yml`, and `.py`, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document is hashed with SHA-256 (first 16 hex chars). Only documents whose hash differs from the previous run (stored in `~/.cache/raphael_rag_hashes.json`) are sent to the `/index` endpoint, making incremental syncs fast.

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials never enter the vector store. The sync also detects **deleted files** — if a previously indexed document no longer exists, it's removed from Qdrant via a `FilterSelector`.

A `reset` flag allows a full re-index from scratch, clearing the collection and re-uploading everything.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when pushing documents.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook, which provisions raphael-rag on the Orin host. The earlier **`migrate-tier0-to-orin-nano.yml`** playbook shows the service was originally templated for the Orin Nano before being consolidated onto the Orin. The playbook uses a `qdrant_port` variable for the Qdrant connection URL, allowing flexible port configuration.

### Service Layout

The raphael-rag application lives under `/opt/raphael-rag/` on the Orin host, with its model cache at `/opt/raphael-rag/cache`. The Qdrant data directory (`qdrant_storage`) is explicitly excluded from sync scans to avoid indexing binary storage files.

### Data Flow Summary

1. **sync_rag.py** collects and hashes documents from repos and wiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using BAAI/bge-small-en-v1.5.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which returns semantically relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Qdrant** | The specific vector database used here — an open-source vector similarity search engine. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation and docs. |
| **Pydantic** | A Python data validation library used by FastAPI to define and validate request/response models. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy ML frameworks. |
| **BAAI/bge-small-en-v1.5** | A compact embedding model from the Beijing Academy of AI, producing 384-dimensional vectors optimized for English retrieval tasks. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:06 AM EST.*
