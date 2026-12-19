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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. It embeds the text, upserts vectors into Qdrant, and handles deletion of stale entries.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `node_modules`, and `qdrant_storage`, and redacts sensitive text before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which documents have changed since the last sync, so only new or modified files are re-indexed. Deleted files are detected by comparing previous hashes against the current set and removed from Qdrant via `FilterSelector`.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://agx-orin.home:8002`. The script also resolves a human-readable node label from `inventory.json` for logging.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from other lab nodes for indexing and search operations.

### Ansible Playbooks

Deployment is managed through two playbooks in `homelab-iac/playbooks/`:

- **`deploy-orin-rag.yml`** — provisions the raphael-rag FastAPI application on Orin, including the Python environment, model cache, and systemd service setup.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to the Orin Nano, including templated Qdrant client configuration using `{{ qdrant_port }}` and `{{ rag_root }}` variables.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5` via fastembed.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection on localhost:6333.
5. At query time, the Raphael assistant sends search requests to the `/search` endpoint, which returns semantically relevant context chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant context chunks retrieved from a knowledge base before generating a response, reducing hallucinations. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search by meaning rather than keyword matching. |
| **Qdrant** | The open-source vector database used here. It stores embeddings and supports cosine-similarity search. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, RAG search alongside the LLM). |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content so only changed files are re-indexed. |
| **Upsert** | A database operation that inserts a new record or updates an existing one, depending on whether the key already exists. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:04 PM EST.*
